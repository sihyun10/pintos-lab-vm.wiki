### **`load_segment()`에서부터 `lazy_load_segment()`까지 연결되는 흐름**을 정리해보자.  

프로그램이 실행되기 전에 실행파일의 내용을 메모리에 올려야 한다.  
하지만 모든 내용을 한 번에 메모리에 올리면 낭비가 생길 수 있으므로,    
해당 페이지에 실제로 접근할 때까지 기다렸다가 로딩하는 방식인 `lazy loading`을 사용한다.      

#### 1. **`load_segment()`에서 준비**  

`load_segment()`는 ELF 실행파일의 `segment` 하나하나를 읽는다.  
이 `segment`가 메모리에 어떻게 매핑되어야 하는지 계산한다.  
(어디서 부터 읽을지, 몇 바이트를 파일에서 읽을지, 몇 바이트를 0으로 채워야할지)   

```c
struct load_info *info = (struct load_info *)malloc(sizeof(struct load_info));
info->file = file;
info->ofs = ofs;
info->read_bytes = page_read_bytes;
info->zero_bytes = page_zero_bytes;
```

그 후, 이 페이지에 `page fault`가 발생했을 때   
`lazy_load_segment()`가 호출되도록 연결해둔다.  

```c
if (!vm_alloc_page_with_initializer(VM_ANON, upage, writable, lazy_load_segment, info));
```

#### 2. `page fault` 발생 시 ➔ `lazy_load_segment()` 호출한다  

사용자가 아직 로딩되지 않은 페이지에 처음 접근할때, `page fault`를 발생시킨다.  
그때 `vm_alloc_page_with_initializer()`에 등록해둔 `lazy_load_segment()`가 호출된다.  

#### 3. `lazy_load_segment()`에서 진짜로 로딩한다.  

파일에서 필요한 byte 수만큼 읽어 메모리에 올리고  
남은 공간은 0으로 초기화하며   
더 이상 필요 없는 구조체는 해제한다.  