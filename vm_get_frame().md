## vm_get_frame() 함수 구현하기  

사용자 영역에서 사용 가능한 물리 메모리(`frame`)를 하나 할당해주는 함수이다.   
그냥 페이지를 할당만 하는게 아니라, `frame`이라는 메타데이터 구조체에 wrapping해서 반환한다.  
이후 페이지가 이 프레임을 참조하게 되며, 이 둘은 매핑 관계를 형성한다.

### Gitbook 함수 구현 요구사항   

```c
static struct frame *vm_get_frame (void);
```

- **물리 페이지 할당**
  - `palloc_get_page(PAL_USER)`를 사용하여 커널 가상 주소(`kva`)를 얻어야 한다
- **`frame` 구조체 동적 생성**
  - `malloc()` 등을 통해 `struct frame`을 할당하고 `kva`, `page` 필드 초기화
- `page`는 아직 연결되지 않았으므로 NULL로 초기화
- 할당에 실패할 경우를 대비해 지금은 `swap out` 처리를 하지 않아도 된다.  
  - 그 대신, `PANIC ("todo")`와 같은 메시지를 출력하면서 종료하도록 표시  

---

### 구현 코드 - `vm/vm.c`  

```c
static struct frame *
vm_get_frame(void)
{
  void *kva = palloc_get_page(PAL_USER);
  if (kva == NULL)
  {
    PANIC("todo");
  }

  struct frame *frame = malloc(sizeof(struct frame));
  if (frame == NULL)
    PANIC("failed");

  frame->kva = kva;
  frame->page = NULL; // 아직 어떤 페이지와도 매핑되지 않았음

  ASSERT(frame != NULL);
  ASSERT(frame->page == NULL);
  return frame;
}
```

---

### 코드 설명  

| **물리 페이지 할당**  

```c
void *kva = palloc_get_page(PAL_USER);
```  

커널이 제공하는 `palloc_get_page()` 함수로 사용자 영역(`PAL_USER`)에서 물리 페이지 하나를 할당 받는다.  
이 반환값은 커널 가상 주소(`kva`)이다.  

<br>

| 페이지 할당 실패 시, `PANIC` 처리  

```c
if (kva == NULL)
{
  PANIC("todo");
}
```

만약 페이지 할당에 실패하면, 더 이상 사용할 수 있는 물리 메모리가 없다는 뜻이다.  
따라서 `PANIC("todo")`로 중단한다.  

<br>

| **`frame` 구조체 동적 생성**

```c
struct frame *frame = malloc(sizeof(struct frame));
```

새로 할당한 물리 페이지를 관리하기 위해 `frame` 구조체를 힙에 동적 할당한다.  
`struct frame`은 `kva`, `page` 등 메타 정보를 저장한다.  

<br>

```c
if (frame == NULL)
  PANIC("failed");
```

만약 `malloc()`이 실패하면 커널 메모리가 부족한 상태이므로, `PANIC` 처리해준다.  

```c
frame->kva = kva;
frame->page = NULL;
```

위에서 할당한 실제 물리 페이지 주소(`kva`)를 `frame` 구조체에 저장해준다.  
아직 이 프레임에 연결된 `page`는 없으므로 `NULL`로 초기화한다.  

```c
return frame;
```

새로 생성한 `frame`을 반환해준다.  