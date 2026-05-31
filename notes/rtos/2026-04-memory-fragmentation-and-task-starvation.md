# Memory Fragmentation and Task Starvation

## Static Slab Allocation

Using standard library functions like `malloc` causes heap fragmentation over extended uptimes. If a contiguous block of memory cannot be found, the system crashes/panics.

### Possible Solution
1. **Pre-Allocate:** Use a static pool of fixed-size chunks (Slab Allocator) managed by a singly-linked list.
2. **Handoff:** When data arrive at lower pipeline task, it claims a block from the pool, writes the payload, and passes the block *pointer* through RTOS queues.
3. **Zero-Copying overhead:** Subsequent tasks modify or read the data via the same pointer without copying the underlying buffer.
4. **Free Slab:** Immediately return the pointer to the static slab pool the moment pipeline end is confirmed.

```c
/**
 * @brief Slab pool type structure
 */
typedef struct {
    uint8_t data[SLAB_POOL_MAX_DATA_SIZE]; /**< Slab data buffer */
    uint16_t length;                       /**< Slab data buffer 'current held data' length */
} slab_pool_t;

/**
* @brief Slab Pool internal node structure
*/
typedef struct slab_node {
    slab_pool_t slab;       /**< Slab instance */
    struct slab_node *next; /**< Pointer to next node */
} slab_node_t;

/** Slab pool list */
static slab_node_t pool[SLAB_POOL_SIZE];
/** Slab pool list head */
static slab_node_t *free_list = NULL;
```

---

## Quota-Bounded Tasks

Allowing a single high-priority or equal-priority task to completely drain a heavily loaded queue or resource buffer in a single activation cycle risks monopolizing the CPU, starving other critical runtime tasks of execution time.

* **Aggressor Task:** If arrival rate to queue matches or exceeds the task's processing rate, a loop configured to drain the queue entirely will never exit, making deterministic task into a CPU block.
* **Bounded Quotas:** The processing task must consume items from the queue in strict, limited batch sizes rather than looping until empty.
* **Cooperation:** Bounded work should be followed by a blocking operation, delay, event wait, or another scheduler blocking strategy appropriate to the RTOS priority model.

---
