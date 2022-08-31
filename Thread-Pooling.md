We implemented a `ThreadPool` class in order to facilitate thread pooling. The class provides the following methods:

+ `ThreadPool::ThreadPool(int num_threads)`: this creates the thread pool with `num_threads` threads in it. As soon as it begins, the threads begin working, waiting for the user to input a job.
+ `ThreadPool::~ThreadPool()`: the destructor halts and joins the threads in the pool. Any thread actively working on a job is joined only when it finishes.
+ `ThreadPool::add_job(function<void(Params...)> job, Params... params)`: this adds a job to the queue. When a thread begins working on it, it will call the function `job` with parameters `params...` (`job(params...)`).

So for example, you might have:

```cpp
void foo(int n) {
    std::cout << "foo start " << n << std::endl;
    // More code...
    std::cout << "foo end " << n << std::endl;
}

int main() {
    ThreadPool pool{50};
    
    for (int i = 0; i < 200; i++) {
        pool.add_job(foo, i);
    }
}
```

This will output something like:
```
foo start 1
foo start 3
foo start 7
foo start 0
...
foo end 16
foo start 58
...
```

(Notice that due to threading, we can't be sure of the order with which each job will be executed. `foo(0)` will most likely be called first but not executed until the 5th thread has been created.)