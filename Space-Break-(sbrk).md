*See also [Linker](https://github.com/cipryyyy/SAL/wiki/Linker)*

*Documentation of [memory.h](https://github.com/cipryyyy/SAL/blob/main/Kernel/Inc/utils/memory.h) and [memory.c](https://github.com/cipryyyy/SAL/blob/main/Kernel/Src/utils/memory.c), memory management program*

`brk` and `sbrk` are the underlying memory managers used by C programs, invoked indirectly through functions like `malloc()` or `calloc()`. They're called "breaks" because they pause the running program, allocate the requested memory region, return a pointer to it, and then resume execution.
 
## Heap and Stack
 
Data in a program can be allocated in two ways: **statically** (on the stack) or **dynamically** (on the heap).
 
### Static Allocation — The Stack
 
When you declare local variables like this:
 
```c
int main() {
    int a = 23;
    int b = 4;
    // code...
}
```
 
these values are stored on the **stack**, a region of memory that starts at the end of SRAM and grows *backwards* — meaning that as it grows, its addresses get *lower*.
 
The stack follows a **LIFO** (Last In, First Out) policy:
- `push` inserts a new element onto the stack.
- `pop` removes the most recently inserted element.
The last value pushed is always the first one popped.
 
#### Function Calls
 
The stack isn't only used for variables — it also manages **function calls**, which follow the same LIFO order:
 
```c
int c() {
    // code
}
int b() {
    c();
}
int a() {
    b();
}
```
 
Here, `a()` calls `b()`, which calls `c()`. Because calls are stacked, execution must **exit `c()` first**, then `b()`, and finally `a()` — the reverse of the order in which they were called.
 
#### The Stack Pointer
 
The current "head" of the stack — the address where it currently ends — is tracked by the processor's **`sp`** (Stack Pointer) register. Every `push` and `pop` operation updates this register accordingly.
 
### Dynamic Allocation — The Heap
 
Unlike the stack, the heap has no fixed ordering. Its advantage is that memory can be allocated (`malloc()`) and freed (`free()`) in any order, as needed.
 
```c
#include <stdint.h>
#include <stdlib.h>
 
int main() {
    int *a = (int*)malloc(4);                  // allocate 4 bytes
    int *b = (int*)malloc(13);                 // allocate 13 bytes
    int *c = (int*)malloc(2 * sizeof(uint32_t)); // allocate 2 uint32_t
 
    // Do something
    free(a);
 
    // Do something
    free(c);
 
    // Do something
    free(b);
 
    return 0;
}
```
 
## How the Heap Is Used
 
The heap is used behind the scenes by certain functions (such as `printf()`) and middleware (such as **FreeRTOS**). These rely on the `stdlib.h` library, which provides the functions needed to manage heap memory. However, `stdlib.h` needs a low-level "hook" into the hardware to actually perform allocation — this hook is `_sbrk()`.
 
`_sbrk()` provides the basic mechanism for allocating memory and returning a pointer to it. In embedded programming, we're responsible for implementing this function ourselves.
 
### Why the Heap and Stack Grow in Opposite Directions
 
Both the heap and the stack draw from the same pool of RAM — specifically, whatever free space remains after the text, data, and BSS sections. At the start of a program, there's no way to know in advance whether it will need more stack or more heap space, so there's no obviously "optimal" starting point for either.
 
The standard solution is to let both regions start at opposite ends of the free memory area and grow toward each other. This way, all available space can be used, regardless of which region ends up needing more.
 
### The Heap Allocation Problem
 
To understand why the heap is risky in embedded programming, it helps to understand how `_sbrk()`, `malloc()`, and `free()` actually behave:
 
- **`_sbrk()`**: Can only allocate memory contiguously, up to the point where it would collide with the stack. It simply returns a pointer — nothing more.
- **`malloc()`**: Calls `_sbrk()` internally to allocate *n* bytes.
- **`free()`**: Simply records that address `p` now has *n* free bytes available.
Consider a heap of 50 bytes as an example:
 
1. Allocate 20 bytes -> placed at address `0`, pointer `A` returned.
2. Allocate 20 bytes -> placed at address `20`, pointer `B` returned.
3. Free pointer `A` -> we now have 30 free bytes, but split into two separate regions of 20 and 10 bytes.
4. Allocate 21 bytes -> even though 30 bytes are technically free, there's no single contiguous block large enough, so the allocation **fails** and the program cannot proceed.
This is the core problem with heap usage: it leads to **external fragmentation** — pockets of free memory that can't actually be used because they aren't contiguous.
 
In theory, this could be solved through **compaction**: moving all occupied memory into a single contiguous block, leaving one large free region. In practice, though, compaction requires moving data around and updating **every pointer** in the program that references it — an operation that's usually too slow and too resource-intensive to be worthwhile in embedded systems.

## Hot to implement the heap

In order to create a `heap` region we need to declare it in the [linker.ld](https://github.com/cipryyyy/SAL/blob/main/Kernel/Startup/linker.ld) file, along with the heap and stack minimum size

```

  /* heap */
  .heap :
  {
    . = ALIGN(4);
    _sheap = .;
    . = . + _min_heap_size;
    . = . + _min_stack_size;
    _eheap = .;
    . = ALIGN(4);
  } > RAM
```

We save the start address (`_sheap`) and the end address(`_eheap`).

Now we can define the `_sbrk` mechanism, we need to know:
1. Where the stack starts (`_endOfRAM`)
2. Where the stack stops (`_endOfRAM - _min_stack_size`)
3. Where the heap starts

The first thing that we want to do is to defines the limit of the heap:

```C
const uint32_t limitStack = (uint32_t)&_endOfRAM - (uint32_t)&_min_stack_size;  //Stack limit, where it starts minus its minimal length
const uint8_t* max_heap = (uint8_t*)limitStack;             //Heap limit, where it meets the stack
```

`max_heap` is a pointer to `uint8_t` because the `stdlib.h` works with bytes (which are 8 bits long), the values is always a 32bit address of course, so it won't generate an overflow (we are casting pointers, not values).

Now, if we call the `_sbrk` for the first time, we have to define where the heap head is, so where the heap starts.

```C
if (_sbrk_heap_end == NULL) _sbrk_heap_end = &_sheap;
``` 

Next, we check if we can allocate the memory safely.
```C
if (_sbrk_heap_end + incr > max_heap) return (void *)-1;
``` 

In the end, we update the current heap head and return the pointer to the old head (so, where the memory is allocated).

```C
prev_heap_end = _sbrk_heap_end;
_sbrk_heap_end += incr;

return (void *)prev_heap_end;
```

## Memory protection

As previously said, the linker just checks al linking-time that we have enough space to allocate $x$ bytes to the heap and $y$ bytes to the stack, at runtime the `_sbrk` ensures that the heap won't overflow in the stack region, but nothing prevents the opposite, so that the stack goes beyond it's limit and write in the heap region (which will eventually cause memory corruption).

To prevent it, in **ARMv7** we have the `__set_MSPLIM` function ([link](https://developer.arm.com/documentation/107656/0101/Registers/Special-purpose-registers/CONTROL-register/Stack-pointer-limit-registers)), but in older version (like the cortex-m4) we must use the *Memory Protection Unit* (`MPU`) ([link](https://medium.com/embedworld/arm-cortex-m-mpu-explained-memory-attributes-access-control-and-more-0061ec43832f)).

To protect it we define a safe memory zone in the [linker.ld](https://github.com/cipryyyy/SAL/blob/main/Kernel/Startup/linker.ld) file, between the heap and the stack and we enable the protection in this zone.

### Setup the MPU

1. Turn off the MPU, in order to modify it it must be off

```C
MPU_CTRL = 0;
```

2. Define a new region, in this case `region 0`

```C
MPU->RNR  = 0x0;
```

3. Define where the region starts

```C
MPU_RBAR = (uint32_t)&_ssafety;
```

4. Define how the access to the region, in this case:
 * **XN** -> Not executable, `0b1` on bit 28
 * **Access Privilage** -> no access, `0b000` on bit 24
 * **Size** -> 32B, so `0b00100` on bit 1
 * **Enable** -> `0b2` on bit 0

```C
MPU_RASR = (0b000 << 24) | (1 << 28) | (4 << 1) | 1;
```

5. Declare what to do if the region is crossed, in our case we want it to cause a MemoryFault (`MEMFAULTENA`), it will call the `MemManage_Handler()`.

```C
SCB_SHCSR |= (1 << 16);
```

6. Enable MPU and define background memory for not protected area
```C
MPU_CTRL = 0x5;
```

7. Although the Cortex-M4 core executes instructions in-order, peripheral register updates and instruction prefetching introduce hardware-level asynchrony through the **Write Buffer** (which queues memory/peripheral store operations) and the **Pipeline** (where upcoming instructions are fetched and decoded before the MPU configuration actually takes effect). 

To prevent subsequent code from executing before the MPU is *physically* active and enforcing its rules, two specific hardware barriers must be applied:

```C
__asm volatile ("dsb" ::: "memory"); //Data Sync Barrier
__asm volatile ("isb" ::: "memory"); //Instruction Sync Barrier