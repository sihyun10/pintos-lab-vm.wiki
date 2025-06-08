### `read_boundary.c` 테스트 코드 `Fail` 해결  

프로그램이 메모리에 접근할 때, CPU는 가상 주소를 사용한다.  
그 가상 주소가 실제 물리 메모리의 어느 위치인지 알려주는 곳이 페이지 테이블이다.  
`pml4_get_page()`는 이 페이지 테이블을 확인해서, 해당 가상 주소가 실제 메모리에 매핑되어있는지 알려준다.  

```c
// 페이지 매핑 존재 여부 체크
if (pml4_get_page(curr->pml4, ptr + i) == NULL)
{
  exit(-1);
}
```

이렇게 체크해버리면 안되는 이유는 다음과 같다.  

- 어떤 가상 주소는 아직 메모리랑 매핑 안되어있을 가능성이 있다.  
- 이때 만약 내가 프로그램에서 "지금 메모리에 매핑 되어있는지 확인해!" 검사 해버리면  
- 매핑 안되어있어서 "없어요!"하고, 강제로 프로그램을 종료해버린다.  

하지만, 실제 OS는 어떻게 하냐면  

- OS는 페이지 폴트를 처리한다.  
- 페이지 폴트는 프로그램이 아직 메모리와 연결 안 된 가상 주소에 접근하려고 할 때 자동으로 발생하는 예외다.  
- 이 예외가 발생하면 OS는 "이 주소 아직 메모리가 없다. 그럼 이 주소에 필요한 메모리를 할당해주자"하고 처리해준다.  

즉, OS가 직접 필요한 메모리를 넣어주고 다시 시도하도록 해야한다.  

그래서 `check_vaild_buffer()`함수에서  
내가 미리 `pml4_get_page()` 검사해서 매핑이 안되었다고 바로 종료해버리면  
페이지 폴트가 발생해서 OS가 메모리를 할당해 줄 기회조차 못준다.  
그러면 프로그램이 너무 쉽게 죽어버리고, OS가 정상적으로 메모리를 관리하는 흐름이 깨져버린다.  


#### `userprog/syscall.c` 파일 수정  

```c
void check_valid_buffer(const void *buffer, unsigned size)
{
  uint8_t *ptr = (uint8_t *)buffer;
  struct thread *curr = thread_current();

  for (unsigned i = 0; i < size; i++)
  {
    // 유저 주소 범위 체크
    if (!is_user_vaddr(ptr + i))
      exit(-1);

    // 페이지 매핑 존재 여부 체크
    // if (pml4_get_page(curr->pml4, ptr + i) == NULL)
    // {
    //   exit(-1);
    // }
  }
}
```

<br>  

#### 이제 테스트 통과 됨  

![read_boundary](https://github.com/user-attachments/assets/acf198a9-3122-4723-a677-32a8b021dd17)
