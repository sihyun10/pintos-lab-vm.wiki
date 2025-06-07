### `load_segment()` 함수 구현  

`load_segment()`는 프로세스 실행 시 실행 파일의 특정 `segment`를 `user memory` 영역에 로드하기 위해 준비하는 함수이다.  
하지만 즉시 로드하지 않고, `lazy loading` 방식을 적용하기 위해, 각 페이지는 `fault`가 발생할 때만 로드 되도록 초기화해둔다.   

- `file`에서 지정된 위치(`ofs`)부터 `read_bytes`만큼 읽어서 `upage`부터 시작하는 유저 주소 공간에 mapping  
- 나머지 `zero_bytes`만큼은 0으로 초기화  
- 페이지 단위로 반복하며 `vm_alloc_page_with_initializer()`를 호출해 `lazy loading`을 설정  

```c
static bool
load_segment (struct file *file, off_t ofs, uint8_t *upage,
		uint32_t read_bytes, uint32_t zero_bytes, bool writable) {
  ASSERT ((read_bytes + zero_bytes) % PGSIZE == 0);
  ASSERT (pg_ofs (upage) == 0);
  ASSERT (ofs % PGSIZE == 0);

  while (read_bytes > 0 || zero_bytes > 0) {
    /* Do calculate how to fill this page.
     * We will read PAGE_READ_BYTES bytes from FILE
     * and zero the final PAGE_ZERO_BYTES bytes. */
    size_t page_read_bytes = read_bytes < PGSIZE ? read_bytes : PGSIZE;
    size_t page_zero_bytes = PGSIZE - page_read_bytes;

    /* TODO: Set up aux to pass information to the lazy_load_segment. */
    void *aux = NULL;
    if (!vm_alloc_page_with_initializer (VM_ANON, upage, writable, lazy_load_segment, aux))
      return false;

    /* Advance. */
    read_bytes -= page_read_bytes;
    zero_bytes -= page_zero_bytes;
    upage += PGSIZE;
  }
  return true;
}
```

### 📃 **Todo**  

1. `lazy_load_segment()`에 넘겨줄 `aux` 구조체 정의 및 초기화  
  - 어떤 실행 파일에서 읽을 건지 (`file`)  
  - 해당 페이지에 대해 파일에서 읽기 시작할 위치 (`ofs`)  
  - 해당 페이지에서 읽을 byte 수 (`read_bytes`)  
  - 읽은 이후 0으로 채워야 할 byte 수 (`zero_bytes`)
2. `aux`를 `vm_alloc_page_with_initializer()`에 넘겨준다

---

### 1. `lazy_load_segment()`에 넘겨줄 `aux` 구조체 정의 및 초기화  

```c
    struct load_info *info = (struct load_info *)malloc(sizeof(struct load_info));

    info->file = file;
    info->ofs = ofs;
    info->read_bytes = page_read_bytes;
    info->zero_bytes = page_zero_bytes;
```

#### 먼저, `lazy load` 방식이란??   
`lazy loading`은 실행 시점에 모든 페이지를 메모리에 다 올리는게 아니라,  
실제로 접근할 때(`page fault`가 발생할 때) 파일에서 필요한 데이터를 읽어서 메모리에 올리는 방식이다.  

<br>  

#### **왜 `aux` 구조체가 필요할까?**  

```c
bool vm_alloc_page_with_initializer(enum vm_type type, void *upage, bool writable,
                                    vm_initializer *init, void *aux);
```

`vm_alloc_page_with_initializer()`는 다음과 같이 동작한다.  

- `init` : `page fault`가 발생했을 때 호출될 함수이다. (`lazy_load_segment`)  
- `aux` : 그 함수에게 넘겨줄 추가 정보  

지금 당장은 페이지를 메모리에 올리지 않고, 나중에 `fault`가 나면 `lazy_load_segment()`가  
`aux`를 받아서 그 정보를 이용해 파일에서 메모리에 데이터를 읽어오게 된다.   

따라서 `lazy_load_segment()`가 파일에서 어느 위치부터, 몇 바이트를, 어디로 읽을지 알아야한다.  
그래서 `load_info` 같은 구조체를 만들어서 `어떤 실행 파일에서 읽을 건지, 해당 페이지에 대해 파일에서 읽기 시작할 위치, 해당 페이지에서 읽을 바이트 수, 읽은 이후 0으로 채워야 할 바이트 수`를 담아주어야한다.  

나중에 `lazy_load_segment()`가 파일에서 데이터를 읽을 때, 정확히 그 정보로 로딩할 수 있도록 준비하는 단계이다.  

<br>  

#### 왜 `malloc()`을 쓸까?  

```c
struct load_info *info = (struct load_info *)malloc(sizeof(struct load_info));
```

이 구조체는 페이지 하나하나에 다르게 적용되는 정보라서, 루프마다 새로운 `load_info`를 만들어야한다.  
그리고 `page fault`가 발생할 때까지 살아 있어야 하기 때문에,  
`stack`에 만들면 함수가 끝나고 사라지면 안된다.  
그래서 `heap`에 `malloc()`으로 할당한다.  

---

### 2. `aux`를 `vm_alloc_page_with_initializer()`에 넘겨준다   
우리가 구현해둔 `aux`구조체인 `info`를 인자로 넘겨준다.

```c
    if (!vm_alloc_page_with_initializer(VM_ANON, upage,
                                        writable, lazy_load_segment, info))
    {
      free(info);
      return false;
    }
```

---

### 전체 구현 코드  

```c
struct load_info
{
  struct file *file;
  off_t ofs;
  size_t read_bytes;
  size_t zero_bytes;
};
```

```c
static bool
load_segment(struct file *file, off_t ofs, uint8_t *upage,
             uint32_t read_bytes, uint32_t zero_bytes, bool writable)
{
  ASSERT((read_bytes + zero_bytes) % PGSIZE == 0);
  ASSERT(pg_ofs(upage) == 0);
  ASSERT(ofs % PGSIZE == 0);

  while (read_bytes > 0 || zero_bytes > 0)
  {
    /* Do calculate how to fill this page.
     * We will read PAGE_READ_BYTES bytes from FILE
     * and zero the final PAGE_ZERO_BYTES bytes. */
    size_t page_read_bytes = read_bytes < PGSIZE ? read_bytes : PGSIZE;
    size_t page_zero_bytes = PGSIZE - page_read_bytes;

    /* TODO: Set up aux to pass information to the lazy_load_segment. */
    // aux 구조체 설정
    struct load_info *info = (struct load_info *)malloc(sizeof(struct load_info));

    info->file = file;
    info->ofs = ofs;
    info->read_bytes = page_read_bytes;
    info->zero_bytes = page_zero_bytes;

    if (!vm_alloc_page_with_initializer(VM_ANON, upage,
                                        writable, lazy_load_segment, info))
    {
      free(info);
      return false;
    }

    /* Advance. */
    // 다음 페이지를 위해 상태를 업데이트
    read_bytes -= page_read_bytes;
    zero_bytes -= page_zero_bytes;
    upage += PGSIZE;
    ofs += page_read_bytes; // offset 갱신
  }
  return true;
}
```

- 각 페이지마다 file, ofs, read_bytes(읽을 바이트 수), zero_bytes를 담은 load_info 구조체 생성
- vm_alloc_paeg_with_initializer()를 통해 lazy_load_segment를 등록
- 페이지 단위로 상태 갱신 처리 (read_bytes, zero_bytes, upage, ofs)
- 메모리 할당 실패 시 info 구조체 메모리 해제 추가 (free(info))