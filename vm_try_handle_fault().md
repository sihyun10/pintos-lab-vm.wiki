### vm_try_handle_fault() 함수 구현   

이 함수는 `Page Fault`가 발생했을 때, 해당 페이지가 정상적인 접근인지 판단하고,  
필요한 경우 메모리에 로딩까지 수행한다.  

즉, 복구 가능한 페이지 폴트를 처리하는 함수이다.  
성공 시 `true`, 실패시 `false`를 반환한다.   

```c
/* Return true on success */
bool vm_try_handle_fault(struct intr_frame *f UNUSED, void *addr UNUSED,
                         bool user UNUSED, bool write UNUSED, bool not_present UNUSED)
{
  struct supplemental_page_table *spt UNUSED = &thread_current()->spt;
  struct page *page = NULL;
  /* TODO: Validate the fault */

  /* TODO: Your code goes here */

  return vm_do_claim_page(page);
}
```

<br>

📃 **To do**

- [ ] 예외적인 주소 확인   
- [ ] 접근한 주소(`addr`)에 대해 **SPT**(`Supplemental Page Table`)에 페이지가 등록되어 있는지 확인   
- [ ] 만약 해당 주소에 대한 페이지가 존재한다면, 프레임을 할당하고 메모리에 로딩  
- [ ] 예외적인 접근(`읽기 전용 페이지에 쓰기 시도`)은 막아야함.  
- [ ] 올바른 접근인 경우, **페이지를 메모리에 매핑**해주고, 성공 여부 반환  

---

### 예외적인 주소 확인   

접근한 주소가 잘못된 주소인지 검사한다.  

```c
if (addr == NULL || is_kernel_vaddr(addr))
  return false;
```  

예외 조건 : `NULL` 포인터, 커널 주소 공간을 접근한 사용자 접근  
이러한 경우는 복구할 수 없는 접근이므로 `false`를 반환하여  
이후 `page_fault()`에서 `exit(-1)`로 프로세스를 종료시킨다.    

#### [참고] - `userprog/exception.c`    

```c
#ifdef VM
  /* For project 3 and later. */
  if (vm_try_handle_fault(f, fault_addr, user, write, not_present))
    return;
#endif
  /* Count page faults. */
  page_fault_cnt++;

  /* If the fault is true fault, show info and exit. */
  printf("Page fault at %p: %s error %s page in %s context.\n",
         fault_addr,
         not_present ? "not present" : "rights violation",
         write ? "writing" : "reading",
         user ? "user" : "kernel");
  exit(-1); // 여기서 처리!!!
  kill(f);
}
```

<br>

### 접근한 페이지가 메모리에 없을 경우 (`not_present == true`)    

`not_present == true`인 경우는 해당 페이지는 현재 물리 메모리에 없다는 뜻이다.  
이 경우 SPT를 통해 정보를 찾아 복구 가능하면 물리 메모리에 매핑해준다.  

```c
if (not_present)
{
  struct page *page = spt_find_page(spt, addr);
  if (page == NULL)
    return false;
  
  if (write && !page->writable)
    return false;
  
  return vm_do_claim_page(page);
}
```

#### [주소에 해당하는 페이지 탐색]  

먼저, **주소에 해당하는 페이지 탐색**을 한다.  
➔ 현재 스레드의 **SPT**에서 해당 주소의 페이지 정보를 찾는다.  
**SPT**에 등록되지 않은 주소라면 복구 불가능하므로 `false` 반환한다.  

#### [쓰기 권한 검사]  

쓰기 접근(`write == true`)인데, 해당 페이지가 `writable == false`라면  
잘못된 접근이므로 페이지 폴트를 복구할 수 없다고 판단하여 `false`를 반환한다.   

#### [페이지 메모리 매핑 요청]  

해당 페이지가 아직 메모리에 올라오지 않았기 때문에,   
`vm_do_claim_page()`를 통해 (물리) 메모리에 연결한다.  

`vm_do_claim_page()`가 성공하면 해당 페이지가 물리 메모리에 매핑되었음을 의미하며,  
이번 페이지 폴트는 성공적으로 복구된 것이다.  

---

### 구현한 코드 - `vm/vm.c`  

```c
bool vm_try_handle_fault(struct intr_frame *f UNUSED, void *addr UNUSED,
                         bool user UNUSED, bool write UNUSED, bool not_present UNUSED)
{
  struct supplemental_page_table *spt UNUSED = &thread_current()->spt;

  //  잘못된 주소 예외 처리
  if (addr == NULL || is_kernel_vaddr(addr))
    return false;

  // 접근한 페이지가 메모리에 없을 경우
  if (not_present)
  {
    struct page *page = spt_find_page(spt, addr);
    if (page == NULL)
      return false;

    // 쓰기 불가능한 페이지에 write 시도한 경우
    if (write && !page->writable)
      return false;

    // 페이지를 메모리에 매핑
    return vm_do_claim_page(page);
  }
  return false;
}
```