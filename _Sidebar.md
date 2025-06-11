## 🙊 Sihyun's work  

### [개념]  

* [Virtual Memory (가상 메모리)](https://github.com/sihyun10/pintos-lab-vm/wiki/Virtual-Memory-(%EA%B0%80%EC%83%81-%EB%A9%94%EB%AA%A8%EB%A6%AC))  
* [Anonymous Page](https://github.com/sihyun10/pintos-lab-vm/wiki/Anonymous-Page)  

### [발표 내용]  

* [발표 자료 (Week 12‐13)](https://github.com/sihyun10/pintos-lab-vm/wiki/%EB%B0%9C%ED%91%9C-%EC%9E%90%EB%A3%8C-(Week-12%E2%80%9013))

---

### [**Memory Management**]  

#### 1. Supplemental_pate_table 

* [supplemental_page_table_init()](https://github.com/sihyun10/pintos-lab-vm/wiki/supplemental_page_table_init())  
* [spt_find_page()](https://github.com/sihyun10/pintos-lab-vm/wiki/spt_find_page())  
* [spt_insert_page()](https://github.com/sihyun10/pintos-lab-vm/wiki/spt_insert_page())  

#### 2. Frame Management  

* [vm_get_frame()](https://github.com/sihyun10/pintos-lab-vm/wiki/vm_get_frame())  
* [vm_do_claim_page()](https://github.com/sihyun10/pintos-lab-vm/wiki/vm_do_claim_page())  
* [vm_claim_page()](https://github.com/sihyun10/pintos-lab-vm/wiki/vm_claim_page())  

---

### [**Anonymous Page**]  

#### Page Initialization with Lazy Loading
* [vm_alloc_page_with_initializer()](https://github.com/sihyun10/pintos-lab-vm/wiki/vm_alloc_page_with_initializer())   
#### Lazy Loading for Executable
* [load_segment()](https://github.com/sihyun10/pintos-lab-vm/wiki/load_segment())  
* [lazy_load_segment()](https://github.com/sihyun10/pintos-lab-vm/wiki/lazy_load_segment())
* [load_segment() ~ lazy_load_segment() 까지 연결되는 흐름](https://github.com/sihyun10/pintos-lab-vm/wiki/load_segment()-~-lazy_load_segment()-%EA%B9%8C%EC%A7%80-%EC%97%B0%EA%B2%B0%EB%90%98%EB%8A%94-%ED%9D%90%EB%A6%84)
#### 스택 할당 및 vm_try_handle_fault 수정  
* [setup_stack()](https://github.com/sihyun10/pintos-lab-vm/wiki/setup_stack())  
* [vm_try_handle_fault()](https://github.com/sihyun10/pintos-lab-vm/wiki/vm_try_handle_fault())  

#### 오류 해결  
* [read_boundary.c 테스트 오류](https://github.com/sihyun10/pintos-lab-vm/wiki/read_boundary.c-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%98%A4%EB%A5%98)   
* [fork_read.c 테스트 오류](https://github.com/sihyun10/pintos-lab-vm/wiki/fork%E2%80%90read.c-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%98%A4%EB%A5%98)

---

### [**Stack Growth**]   
* [vm_try_handle_fault()에 stack growth 추가](https://github.com/sihyun10/pintos-lab-vm/wiki/vm_try_handle_fault()%EC%97%90-stack-growth-%EC%B6%94%EA%B0%80)