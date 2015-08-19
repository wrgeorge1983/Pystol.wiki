All this is, at the moment, is a cache for notes about the code.


The Experimental Futures branch was an attempt to leverage additional CPU Cores (previously unavailable) for better concurrency when polling devices.  

particularly [_iactive.py:test_wb_switches](https://github.com/wrgeorge1983/Pystol/blob/1c0f6681b830e3b439f39d25ff2bd6e43370fba2/_iactive.py#L504-L587) and report_completion were modified to half-hazardly support the `multiprocessing` library `ThreadPool` class (the existing strategy), as well as `concurrent.futures.ThreadPoolExecutor` and `concurrent.futures.ProcessPoolExecutor`.

`ThreadPoolExecutor` is a wash, as expected.  Performed slightly worse, but within the margin of error.  

`rocessPoolExecutor` was much more successful, but the strategy implemented in this branch was wholly unsuitable for a process based approach.  Process based approaches must account for inter-process pickling/de-pickling of objects and at this stage throwing entire `NetworkDevice` objects through that pipeline is unrealistic.  

It's clear that the correct approach, or at least, the reasonably achievable approach given my knowledge at this time, is to push the concurrency much further down the stack.  

Right now we're building the whole object and sending it to the threads/processes to execute a given method.

```python
def populate_device(device):
    device.populate()

devices = [...]
pool.map_async(poll_device, devices)
```

So the function we're parallelizing is directly dealing with the objects in question, and that works fine for threads in this case, but not so much with processes.  Everything runs, but the original objects are untouched and we can't access the results.  Attempting to return from populate_device() is where the pickling requirement raises it's head.  

One thing that's curious to me is that the code is demonstrably functioning otherwise (it can be proven that the code is executing in each new process and is using the correct state for each object).  So object state is going INTO these processes but not coming back out, which is confusing and could be a hint at the right way forward the next time I try this.
