### Pointers in c/c++
Pointers are the datatypes that can hold memory addresses.
it enables the programmer to access memory locations. 
Pointer variables are stored in stack memory as local variables. it may point to
dynamically allocated heap memory blocks.
Pointer allocation/deallocation scenarios:
1. Dangling pointers: Dangling pointer points to a memory location that is already
freed. Dangling pointer may cause runtime issues while freeing since it has been already freed. 
2. Memory leak: Memory leak happens when a locally allocated pointer is not freed properly after the program execution.
this may exist in memory even after program execution causing memory wastage.
Contrary to Dangling pointers, Memory leak happens when we forget to deallocate an allocated memory. 
3. Uninitialized pointer can take a random undefined value at initalization. whereas null pointer points it to 0;
A pointer that has not been initalized to anything (not even NULL) is called as wild pointer. 

### Finding custom allocated memory size
There is no mechanism to find out the size of a memory pointed by a pointer.
sizeof(*ptr) always return size of the pointer type, not the pointed memory size.
Its always better to use custom allocator and to store the size of memory in the first 
blocks of newly allocated memory.

```
void* cust_allocate(size_t size) {
        void* mem = malloc(size+sizeof(size));
        *(size_t*)mem = size;
        return (size_t*)mem+sizeof(size_t);
}
void cust_free(void* mem) {
        free((size_t*)mem-sizeof(size_t));
}
int main() {
        void* mem = cust_allocate(10);
        size_t size = *((size_t*)mem-sizeof(size_t));
        cout << " size allocated = " << size;
        cust_free(mem);
}
```

In the above snippet, we allocate size+sizeof(size_t) for storing size of
newly allocated bits in the first size_t block.

### Allocating 2d arrays in cpp

Allocating 2d arrays can be done using
1. mallocing double pointer
2. mallocing single dimentional array of size mxn and accessing [i,j] using nxi+j where n is the 
column size.
3. Using array of pointers; each element of the pointer array stores pointer to an array size = row size.

```
        int m =10;
        int n = 2;
// method 1
        int** arr = (int**) malloc(m*sizeof(int*));
        for(int i = 0;i<m; i++) {
                arr[i] = (int*) malloc(n*sizeof(int));
        }
        for(int i = 0;i<m; i++) {
                for(int j = 0;j<n; j++) {
                        arr[i][j] = i;
                        std::cout << arr[i][j] << " ";
                }
                cout << std::endl;
        }
// method 2 - using 1d array
        cout << " method 2" << endl;
        int* arr2 = (int*) malloc(m*n*sizeof(int));
        for(int i = 0;i<m*n; i++) {
                arr2[i] = i;
        }
        for(int i  = 0; i<m; i++) {
                for(int j  = 0; j<n; j++) {
                        cout << arr2[i*n+j] << " ";
                }
                cout << std::endl;
        }
// method 3
        cout << " method 3" << endl;
        int* arr3[m];
        for(int i = 0;i<m; i++) {
                arr3[i] = (int*) malloc(n*sizeof(int));
        }
        for(int i = 0;i<m; i++) {
                for(int j = 0;j<n; j++) {
                        arr3[i][j] = i; 
                        std::cout << arr3[i][j] << " ";
                }
                cout << std::endl;
        }
```
### Void pointers
Void pointers are generic pointer types that can hold any types of memory address.
Void pointers cant be dereferenced, so following snippet will fail due to compilation error.

```
int a = 10;
void* ptr = &a;
printf("%d", *ptr);
```

calloc and malloc returns void* type which can be casted to the required type.
void pointers can be used to implement generic functions.
