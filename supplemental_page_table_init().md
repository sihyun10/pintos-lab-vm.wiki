### Supplemental Tabel Page 구현  

가장 먼저 구현해야하는 것이 `Supplemental Table Page`이다.  

기존의 `page table`을 보완하기 위해 만든 것으로, `page`들에 대해 추가적인 데이터로 페이지 테이블을 보완하기 위한 목적을 가지고 있다.  
아래 2가지 기능을 수행한다.  
- Page Fault 발생 시 커널이 `spt`에서 오류가 발생한 가상 페이지를 조회하여 어떤 데이터가 있어야 하는지 확인한다.  
- 프로세스가 종료될 때 커널이 `spt`를 참조하여 어떤 리소스를 `free`시킬 것인지 결정한다.   

#### SPT 구조체  

`spt`에서는 프로세스가 요청한 페이지들에 대해서 물리 페이지를 할당하기 위해서 해시 테이블 자료구조가 사용된다.  

```c
struct supplemental_page_table
{
  struct hash hash_table;
};

/* Hash table. */
struct hash {
  size_t elem_cnt;            /* Number of elements in table. */
  size_t bucket_cnt;          /* Number of buckets, a power of 2. */
  struct list *buckets;       /* Array of `bucket_cnt' lists. */
  hash_hash_func *hash;       /* Hash function. */
  hash_less_func *less;       /* Comparison function. */
  void *aux;                  /* Auxiliary data for `hash' and `less'. */
};
```

해시 테이블은 `(key, value)`로 데이터를 저장하는 자료구조다.  
평균적으로 검색/삭제/삽입이 `O(1)`의 시간복잡도를 가진다.  
따라서 빠르게 데이터를 검색 가능하다.  

---

🛠️ 첫번째 목표  

`vm/vm.c`에서 `struct supplemental_page_table`의 자료구조를 설계하고,  
초기화 함수 `supplemental_page_table_init()`을 구현해야한다.  

1. SPT에 사용할 자료구조 설계 - `vm/vm.c`  

SPT는 각 유저 프로세스마다 존재하는 가상 페이지 정보를 저장하는 테이블이다.  
페이지 폴트가 발생했을 때, 어떤 데이터를 로드해야 할지, 어떤 타입의 페이지인지 등을 이 테이블에서 확인한다.  

Pintos에서는 해시 테이블을 SPT의 기반 자료구조로 사용하는 것이 일반적이다.  

```c
struct supplemental_page_table
{
  struct hash hash_table; // 해시 구조체 추가
};
```

`hash_table`은 페이지 주소를 키로, 페이지 정보를 값으로 저장하는 해시 테이블이다.  

---

2. Hash용 page 구조체 설계 - `include/vm/vm.h`  

이제 해시 테이블에서 사용할 `page` 구조체도 필요하다.  
이 구조체는 후에 다양한 타입의 페이지를 다룰 때 확장된다.  

```c
struct page
{
  const struct page_operations *operations;
  void *va;            /* Address in terms of user space */
  struct frame *frame; /* Back reference for frame */

  /* Your implementation */ - 추가한 부분
  struct hash_elem hash_elem; /* 해시 테이블에 사용될 요소 */
  bool writable;

  // …
};
```

![hash_elem](https://github.com/user-attachments/assets/fbbab847-1464-4144-907e-8fdd7e70bc55)  

---

3. 해시 테이블에 사용할 해시 및 비교 함수 구현 - `page_hash(), page_less()` - `vm/vm.c`  

해시 테이블 사용을 위해 두 함수가 필요하다.  

```c
bool hash_init (struct hash *hash, hash_hash_func *hash_func,
                    hash_less_func *less_func, void *aux);
```

- 해시 함수 (`page_hash`)   
  - 요소의 데이터를 해싱한 값을 unsigned int 범위 내에서 반환한다.

```c
static unsigned page_hash(const struct hash_elem *e, void *aux UNUSED)
{
  const struct page *p = hash_entry(e, struct page, hash_elem);
  return hash_bytes(&p->va, sizeof(p->va));
}
```

- 비교 함수 (`page_less`)   
  - 요소 a와 b에 저장된 키들을 비교한다.
  - a가 b보다 작으면 true, 그렇지 않으면 false  

```c
static bool page_less(const struct hash_elem *a,
                      const struct hash_elem *b,
                      void *aux UNUSED)
{
  const struct page *pa = hash_entry(a, struct page, hash_elem);
  const struct page *pb = hash_entry(b, struct page, hash_elem);

  return pa->va < pb->va;
}
```  

---

4. `supplemental_page_table_init()` 구현 - `vm/vm.c`  

spt를 초기화해주는 역할을 수행한다.  

- 해시 테이블로 `spt`를 구현했기에 `hash_init()` 함수를 통해 초기화해준다.  
- 이 함수는 새로운 프로세스가 시작될때(`userprog/process.c`의 `initd`함수)와 프로세스가 포크될 때 (`process.c`의 `__do_fork()`) 호출된다.   

```c
void supplemental_page_table_init(struct supplemental_page_table *spt UNUSED)
{
  hash_init(&spt->hash_table, page_hash, page_less, NULL);
}
```
