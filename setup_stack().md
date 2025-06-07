### setup_stack() 함수 구현  

이 함수는 유저 프로세스의 스택 페이지를 초기화하는 함수이다.  
프로세스가 시작되기 전에 스택을 사용할 수 있도록 스택용 페이지를 하나 메모리에 준비해주는것이다.   

즉, 사용자 프로세스가 사용할 최초의 스택 페이지를 즉시 물리 메모리와 연결하고,   
스택임을 표시해주며, 사용자 `rsp` 레지스터를 맞춰주는 함수이다.  

```c
/* Create a PAGE of stack at the USER_STACK. Return true on success. */
static bool
setup_stack(struct intr_frame *if_)
{
  bool success = false;
  void *stack_bottom = (void *)(((uint8_t *)USER_STACK) - PGSIZE);

  /* TODO: Map the stack on stack_bottom and claim the page immediately.
   * TODO: If success, set the rsp accordingly.
   * TODO: You should mark the page is stack. */
  /* TODO: Your code goes here */

  return success;
}
```

<br>

📃 **To do**  

1. `stack_bottom` 주소 계산  
2. `vm_alloc_page_with_initializer()`로 스택 페이지 예약    
3. `vm_claim_page()`로 (물리) 프레임에 즉시 매핑    
4. `rsp = USER_STACK`으로 스택 포인터 설정  
5. 성공 여부 반환  

---

### 1. `stack_bottom` 주소 계산
```c
void *stack_bottom = (void *)(((uint8_t *)USER_STACK) - PGSIZE);
```

사용자 스택은 보통 위쪽에서 아래로 성장하므로, 스택의 가장 아래 주소는 `USER_STACK` - `PGSIZE`이다.  
이 주소에 스택의 첫 페이지를 할당하게 된다.  

<br>  

### 2. `vm_alloc_page_with_initializer()`로 스택 페이지 예약  

이 페이지를 어떻게 만들지, 어떤 성격인지, 어떻게 초기화할지를 정해준다.   
➔ 파일과 관련 없는 빈 메모리 페이지 하나를 할당하고, 여긴 스택이니까 스택용 표시와 쓰기 가능해야하고, 지금 바로 할당할꺼니까 `lazy` 초기화는 없어도 된다.  

```c
success = vm_alloc_page_with_initializer(VM_ANON | VM_MARKER_0, stack_bottom, true, NULL, NULL);
```  

- `VM_ANON` : 익명 페이지임을 나타냄  
  - 파일과 연결되지 않은 페이지
  - 스택이나 힙 등 그냥 메모리에 할당된 공간   
- `VM_MARKER_0` : 이 페이지가 스택이라는 표시로 사용하는 `marker`   
  - 무슨 용도로 만든 페이지인지 표시하는 `marker`이기에 스택용으로 사용하자고 약속 의미임
- `stack_bottom` : 이 페이지를 어디에 할당할지 주소 (`USER_STACK - PGSIZE`)
- `writable = true` : 사용자 스택은 쓰기 가능해야 하므로 `true`   
- `NULL, NULL` : `lazy load` 초기화 함수는 필요 없음 → 즉시 할당할거니까  
 
<br>

### 3. `vm_claim_page()`로 (물리) 프레임에 즉시 매핑  

```c
success = vm_claim_page(stack_bottom);
```

`vm_claim_page()`를 통해 프레임을 즉시 할당하고, 해당 주소와 연결한다.  
`lazy`가 아닌 즉시 로딩 방식이므로 꼭 필요하다.  

<br>

### 4. `rsp = USER_STACK`으로 스택 포인터 설정    

```c
if_->rsp = USER_STACK;
```  

`rsp`는 현재 스택이 비어있을 때 가장 위의 주소를 가리켜야한다.  
따라서 `rsp = USER_STACK`은 스택이 아직 아무것도 `push`되지 않았을 때의 상태를 나타낸다.  

<br>  

### 5. 성공 여부 반환  

모든 단계가 성공하면 `true` 반환   

---

### 구현 코드  

```c
static bool
setup_stack(struct intr_frame *if_)
{
  bool success = false;
  void *stack_bottom = (void *)(((uint8_t *)USER_STACK) - PGSIZE);

  // 1. 페이지 할당
  success = vm_alloc_page_with_initializer(VM_ANON | VM_MARKER_0, stack_bottom, true, NULL, NULL);
  if (!success)
    return false;

  // 2. 즉시 페이지 로딩 (물리 프레임에 연결)
  success = vm_claim_page(stack_bottom);
  if (!success)
    return false;

  // 3. 사용자 스택 포인터 설정
  if_->rsp = USER_STACK;

  return success;
}
```