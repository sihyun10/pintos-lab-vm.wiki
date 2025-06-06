### 들어가기에 앞서  

먼저 `lazy_loading`이 어떻게 진행되는지 알아보자.   

- 커널이 새로운 `page`를 요청 받으면 `vm_alloc_page_with_initializer()`를 호출  
- `initializer`는 페이지 구조를 할당하고, 페이지 `type`에 따라 적절한 `initializer`를 할당하고 `spt`에 페이지를 추가 후 `userprogram`으로 반환  
- 해당 페이지에 `access` 호출이 오면 내용이 없는 페이지이므로, `page fault`가 발생  
  - 내용 X, 할당된 물리 프레임도 X ➔ `page fault` 발생  
  - 접근한 메모리의 물리 프레임이 존재하지 않다는 것이 확인된다면 이때가 바로 `loading`이 필요한 시점!  
- `uninit_initialize()`를 호출해서 이전에 설정한 `initializer`를 호출  
- `page`를 `frame`과 연결하고 `lazy_load_segment()`를 호출해서 필요한 데이터를 물리 메모리에 올림  

---

### `vm_alloc_page_with_initializer()` 함수 구현  

`page` 구조체를 생성하고, 적절한 초기화 함수를 설정한다.   

<img width="743" alt="image" src="https://github.com/user-attachments/assets/c176c8ae-afd5-4ff6-bf34-96d8ba67a102" />     
 
---

구현해야할 부분은 다음과 같다.  

> 페이지를 생성하고, VM 유형에 따라 `initializer`를 가져온 후,  
> `uninit_new()`를 호출하여 "uninit" 페이지 구조체를 생성한다.  
> `uninit_new()`를 호출한 후, 필드를 수정해야한다.  
> 마지막으로 해당 페이지를 `spt`에 삽입한다.  

### 1. 페이지를 생성하고, `VM` 유형에 따라 `initializer`를 가져온다.  

- **페이지 생성**  

```c
struct page *p = malloc(sizeof(struct page));  
if (p == NULL)
  return false;
```  

- **`VM` 유형에 따라 `initializer`를 가져온다.**  

먼저 `vm_type`에 어떤 것들이 들어있는지 봐보자.  

```c
enum vm_type
{
  /* page not initialized */
  /* 페이지가 초기화 되지 않음 */
  VM_UNINIT = 0,
  /* page not related to the file, aka anonymous page */
  /* 파일과 관련 없는 페이지. 즉, 익명 페이지 */
  VM_ANON = 1,
  /* page that realated to the file */
  /* 파일과 관련된 페이지 */
  VM_FILE = 2,
  /* ... */
};
```  

여기서 `VM_ANON`(익명 페이지), `VM_FILE`(파일과 연관된 페이지)을 처리한다.  
현재 프로젝트는 `lazy allocation`이 필요한 페이지 타입이 이 2가지이기 때문이다.   

<br>  

`VM_ANON` 타입이면 `anon_initializer`  
`VM_FILE` 타입이면 `file_backed_initializer`를 함수 포인터로 전달해야 한다.  

객체 지향 프로그래밍의 "class 상속"개념이 **함수 포인터**를 사용함으로써 구현 가능하다.  
`bool (*page_initializer)(struct page *, enum vm_type, void *)`의 리턴 타입과 매개수의 타입이 일치하는 함수를 전달하면 된다.    

```c
bool anon_initializer (struct page *page, enum vm_type type, void *kva);
bool file_backed_initializer (struct page *page, enum vm_type type, void *kva);
```

즉, 필요에 따라 갈아끼울 수 있게 구현 가능하다.

#### [구현 코드]  

```c
bool (*page_initializer)(struct page *, enum vm_type, void *);

switch (VM_TYPE(type))
{
case VM_ANON:
  page_initializer = anon_initializer;
  break;
case VM_FILE:
  page_initializer = file_backed_initializer;
  break;
default:
  free(p);
  return false;
}
```

---

### 2. `uninit_new()`를 호출하여 "uninit" 페이지 구조체를 생성한다.  

- `uninit_new()`를 호출해 초기화   
  - `uninit` 페이지는 실제 메모리를 아직 할당하지 않은 상태이며, 나중에 `page_fault`가 발생했을 때, `initializer()`를 통해 실제로 할당됨
  - `uninit_new()`를 사용함으로써 `lazy loading` 구조를 깨지 않으면서 페이지를 예약해놓는 방식으로 설계된다.

```c
uninit_new(p, upage, init, type, aux, page_initializer);
```

> `uninit_new()`함수를 봐보자.  

```c
void
uninit_new (struct page *page, void *va, vm_initializer *init,
	enum vm_type type, void *aux,
	bool (*initializer)(struct page *, enum vm_type, void *)) {
  ASSERT (page != NULL);

  *page = (struct page) {
    .operations = &uninit_ops,
    .va = va,
    .frame = NULL, /* no frame for now */
    .uninit = (struct uninit_page) {
      .init = init,
      .type = type,
      .aux = aux,
      .page_initializer = initializer,
    }
  };
}
```

- **page->operations**에는 `uninit_ops`가 담기는데 이 구조체를 보면 `swap_in`에 `uninit_initialize`가 담겨있다.    

```c
static const struct page_operations uninit_ops = {
  .swap_in = uninit_initialize,
  .swap_out = NULL,
  .destroy = uninit_destroy,
  .type = VM_UNINIT,
};
```

페이지가 로딩될때, `swap_in`이 호출되면서 초기화가 이루어진다.  

---

### 3. `uninit_new()`를 호출한 후, 필드를 수정해야한다.  

```c
p->writable = writable;
```

- 매개변수 `writable`을 `page` 구조체의 `writable`(쓰기 가능 여부) 필드에 할당한다.  

🧐 왜 `writable` 필드 값을 설정해주어야하는 이유?  
`uninit_new()`함수를 보면 `writable`은 매개변수로 전달받지 않으므로, 설정할 방법이 없다.    

![uninit_new()](https://github.com/user-attachments/assets/9bd3321b-2446-4b83-aee5-8a85291dc667)  

따라서 `vm_alloc_page_with_initializer()` 함수에서 직접 설정한다.  
또한 `uninit_new()`함수가 호출된 이후에 해야한다.  
그 이유는 `uninit_new()`에서 구조체 내용이 전부 새로 할당되기 때문이다.  

--- 

### 4. 마지막으로 해당 페이지를 spt에 삽입한다.   

`page`를 새로 만들었으니까 `spt` 페이지 테이블에 삽입해야한다.  

```c
return spt_insert_page(spt, p);
```


---

### [최종 코드]  

```c
bool vm_alloc_page_with_initializer(enum vm_type type, void *upage, bool writable,
                                    vm_initializer *init, void *aux)
{

  ASSERT(VM_TYPE(type) != VM_UNINIT); // VM_TYPE이 UNINIT이면 안되므로 ASSERT

  struct supplemental_page_table *spt = &thread_current()->spt;

  // upage가 이미 SPT에 있는지 확인
  if (spt_find_page(spt, upage) == NULL)
  {
    struct page *p = malloc(sizeof(struct page)); // 페이지 생성
    if (p == NULL)
      return false;

    bool (*page_initializer)(struct page *, enum vm_type, void *); // 객체 지향 프로그래밍의 클래스 상속 개념 적용

    // VM_TYPE에 따라 initializer 함수 선택
    switch (VM_TYPE(type))
    {
    case VM_ANON:
      page_initializer = anon_initializer;
      break;
    case VM_FILE:
      page_initializer = file_backed_initializer;
      break;
    default: // 지원하지 않는 type이면 free 후 false 반환
      free(p);
      return false;
    }
    
    // uninit_new()를 호출해 초기화 ➔ uninit 타입의 페이지로 초기화함
    uninit_new(p, upage, init, type, aux, page_initializer); 
    p->writable = writable;

    // 해당 페이지를 spt에 삽입
    return spt_insert_page(spt, p);
  }
err:
  return false;
}
```

- 주어진 `upage` 주소에 대해 `SPT`에 이미 매핑된 페이지가 없는 경우에만 동작
- 페이지 타입(`VM_ANON`, `VM_FILE` 등)에 따라 적절한 `initializer` 함수 선택
- `uninit_new()`를 통해 **UNINIT** 상태의 `page`를 생성하고 필드 구성
- 생성된 페이지의 `writable` 속성 설정
- 최종적으로 `supplemental page table(spt)`에 해당 페이지 삽입한다.