There is no mechanism to find out the size of a memory pointed by a pointer.
sizeof(*ptr) always return size of the pointer type, not the pointed memory size.
Its always better to use custom allocator and to store the size of memory in the first 
blocks of newly allocated memory.

`void* cust_allocate(size_t size) {`
        `void* mem = malloc(size+sizeof(size));`
        `*(size_t*)mem = size;`
        `return (size_t*)mem+sizeof(size_t);`
`}`
`void cust_free(void* mem) {`
        `free((size_t*)mem-sizeof(size_t));`
`}`
`int main() {`
        `void* mem = cust_allocate(10);`
        `size_t size = *((size_t*)mem-sizeof(size_t));`
        `cout << " size allocated = " << size;`
        `cust_free(mem);`
`}`


In the above snippet, we allocate size+sizeof(size_t) for storing size of
newly allocated bits in the first size_t block.

