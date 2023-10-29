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
Allocating 2d arrays in cpp is identical to c.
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
