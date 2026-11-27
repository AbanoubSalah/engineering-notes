# Custom Heap Allocator Levels

## Malloc/Free Functions Analysis
### Heap Metadata Structure

```c
typedef struct heap_t {
    /* Total 6-bytes in size */
    heap_t* prvChunkPtr; /* Pointer to previous chunk */
    heap_t* nxtChunkPtr; /* Pointer to next chunk */
    int size_flag;       /* | 15-bits for size | 1-bit in-use flag; set means in-use else free | */
};
```

```mermaid
block-beta
  columns 4
  block:Header:3
    columns 3
    prev["+0x00: prvChunkPtr (2B)"]
    next["+0x02: nxtChunkPtr (2B)"]
    flag["+0x04: size_flag (2B)\n[size << 1 | in_use]"]
  end
  payload["+0x06: User Payload (size bytes)\n(Returned pointer = chunk + 6)"]

  style prev fill:#1e293b,stroke:#64748b,color:#f8fafc
  style next fill:#1e293b,stroke:#64748b,color:#f8fafc
  style flag fill:#334155,stroke:#94a3b8,color:#f8fafc
  style payload fill:#0f172a,stroke:#38bdf8,color:#e0f2fe
```

### Malloc Function

```c
/* DISPLAY WARNING: Type casts are NOT being printed */

void * malloc(int size)
{
  heap_t *phVar1;
  heap_t *uVar4;
  heap_t *uVar3;
  uint prvChunkSize;
  uint prvChunk_size_flag;
  
  phVar1 = DAT_2400;
  uVar3 = DAT_2400;
  if (DAT_2404 != '\0')
  {
    /* initiate malloc allocator */
    *(DAT_2400 & 0xfffe) = DAT_2400;
    *(&phVar1->nxtChunkPtr & 0xfffe) = phVar1;
    *(&phVar1->size_flag & 0xfffe) = (DAT_2402 + -6) * 2;
    DAT_2404 = '\0';
    uVar3 = DAT_2400;
  }
  do
  {
    /* Loop over chunks looking for free and matched sized chunk */
    prvChunk_size_flag = *(&uVar3->size_flag & 0xfffe);
    if (((prvChunk_size_flag & 1) == 0) &&
       (prvChunkSize = prvChunk_size_flag >> 1, size <= prvChunkSize))
    {
      if (prvChunkSize < size + 6U)
      {
        /* Chunk size exactly match required plus 6 (metadata size) */
        *(&uVar3->size_flag & 0xfffe) = prvChunk_size_flag | 1;
      }
      else
      {
        /* Split left-over as next chunk */
        *(&uVar3->size_flag & 0xfffe) = size * 2 | 1;
        uVar4 = &uVar3[1].prvChunkPtr + size;
        *(uVar4 & 0xfffe) = uVar3;
        *(&uVar4->nxtChunkPtr & 0xfffe) = *(&uVar3->nxtChunkPtr & 0xfffe);
        *(&uVar4->size_flag & 0xfffe) = ((prvChunkSize - size) + -6) * 2;
        *(&uVar3->nxtChunkPtr & 0xfffe) = uVar4;
      }
      return uVar3 + 1;
    }
    phVar1 = *(&uVar3->nxtChunkPtr & 0xfffe);
    /* Loop condition makes sure next address is increasing and not wrapped around */
  } while ((uVar3 <= phVar1) && (uVar3 = phVar1, phVar1 != DAT_2400));
  puts(s_Heap_exausted;_aborting._444a); /* This typo is included in binary not mine! */
  do
  {
                    /* WARNING: Do nothing block with infinite loop */
  } while( true );
}
```

```mermaid
flowchart TD
    A["malloc(size)"] --> B{"*(0x2404) != 0?\n(Heap uninitialized)"}
    B -- Yes --> C["Initialize head chunk @ 0x2400"]
    B -- No --> D["Start @ head (0x2400)"]
    C --> D

    D --> E["Read size_flag"]
    E --> F{"(isFree) && (chunkSize >= size)"}

    F -- Yes --> G{"(chunkSize) < (size + 6)?\n(Too small to split)"}
    G -- Yes --> H["Mark as in-use"]
    G -- No --> I["Split chunk"]
    H --> J["(Return chunk + 6) payload_ptr"]
    I --> H

    F -- No --> K["Advance to next chunk"]
    K --> L{"Check nxtAddress is increasing and not equal 0x2400"}
    L -- Yes --> M["Advance to next"]
    L -- No --> N["puts('Heap exhausted; aborting.')\nInfinite loop"]
    M --> E
```

### Free Function

```c
/* DISPLAY WARNING: Type casts are NOT being printed */
void free(void *curChunkDataAddress)
{
  heap_t *curChunkPtr;
  heap_t *nxtChunkPtr;
  uint chunk_size_flag;
  uint nxtChunkAddress;
  int prvChunkAddress;
  
  curChunkPtr = curChunkDataAddress + -6;
  nxtChunkAddress = *(curChunkDataAddress - 2U & 0xfffe) & 0xfffe;
  *(curChunkDataAddress - 2U & 0xfffe) = nxtChunkAddress;
  prvChunkAddress = *(curChunkPtr & 0xfffe);
  chunk_size_flag = *(prvChunkAddress + 4U & 0xfffe);
  if ((chunk_size_flag & 1) == 0)
  {
    /* Previous chunk is free. (backward consolidation) */
    /* This is an arbitrary write primitive vulnerability since there are no- */
    /* memory address checks before write */
    *(prvChunkAddress + 4U & 0xfffe) = nxtChunkAddress + chunk_size_flag + 6;
    *(prvChunkAddress + 2U & 0xfffe) = *(curChunkDataAddress - 4U & 0xfffe);
    *(*(curChunkDataAddress - 4U & 0xfffe) & 0xfffe) = prvChunkAddress;
    curChunkPtr = *(curChunkPtr & 0xfffe);
  }
  nxtChunkPtr = *(&curChunkPtr->nxtChunkPtr & 0xfffe);
  chunk_size_flag = *(&nxtChunkPtr->size_flag & 0xfffe);
  if ((chunk_size_flag & 1) == 0)
  {
    /* Next chunk is free. (forward consolidation) */
    *(&curChunkPtr->size_flag & 0xfffe) = *(&curChunkPtr->size_flag & 0xfffe) + chunk_size_flag + 6
    ;
    *(&curChunkPtr->nxtChunkPtr & 0xfffe) = *(&nxtChunkPtr->nxtChunkPtr & 0xfffe);
    *(nxtChunkPtr & 0xfffe) = curChunkPtr;
  }
  return;
}
```

```mermaid
flowchart TD
    A["free(curChunkDataAddress)"] --> B["Clear in-use bit"]
    B --> C{"Is previous free?"}

    C -- Yes --> D["Backward consolidation and set current equal previous"]
    C -- No --> E{"Is next free?"}
    D --> E

    E -- Yes --> F["Forward Consolidation"]
    E -- No --> G["Return"]
    F --> G
```

---

## 14. Algiers

This level expects username with password between 8-16 bytes in length and validate them.

Problems with code:

* Custom implementation of [malloc/free](#mallocfree-functions-analysis) is not safe to use, absence of checking by assuming only the program control metadata. Allowing attacker to modify metadata and control of program flow.
* This binary takes more input than was reserved by malloc causing heap buffer overflow which corrupts it's metadata. With carefully crafted input it can become an arbitrary write, controlling the flow of the program.

Possible remediation:

* Use of tested malloc/free implementations or as per MISRA recommendation eliminate it's use altogether.
* Accepting input size matching what the buffer can handle. static analyzer can detect this type of bugs.

---

## 18. Chernobyl

Program accepts command "access [your name] [pin]" to open the lock

Analysis:

* Uses custom [malloc/free](#mallocfree-functions-analysis) implementation.
* Looking at the program decompilation in *ghidra* shows that the program accepts one additional command "new [your name] [pin]". Also it accepts multiple commands separated by ";" e.x. "new user1 123;new user2 123".
* Uses expandable table for users credentials allocated in heap that indexed by a hash function (bins) and each bin have constant number of entries that stores user name and pin

```c
typedef struct binEntry_t {
  char name[16]; /* User name */
  int	pin;       /* User's pin */
};

typedef struct table_header_t {
  int	curEntryCount;        /* Current total entries */
  int bitsCount;            /* Bit length for max entries */
  int binCapacity;          /* Bin holding capacity */
  binEntry_t ** entriesArr; /* Hold pointers to each bin. |binEntry_t*|binEntry_t*|...| */
  int **	curBinCountArr;   /* Current bin total count */
};
```

* Upon reaching a watermark the program expand the table by doubling it's bin size then rehash the existing users into the new one.

Problems with code:

* Code doesn't check if bin is full before inserting new user which causes heap buffer overflow.
* Using arbitrary address write primitive from `free` function the program flow can be controlled.

Possible remediation:

* Checking boundaries before inserting to the table.
* As mentioned in *Algiers* of malloc/free usage also apply here.

---
