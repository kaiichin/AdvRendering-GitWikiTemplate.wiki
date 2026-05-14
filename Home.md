# Unity Object Pooling Benchmark

## 1. Research

For this project, I researched object pooling as a Unity optimization technique.

Object pooling means that objects are created before they are needed, stored somewhere, and reused later instead of being created and destroyed all the time. Unity Learn explains that object pooling is useful when a project rapidly creates and destroys the same GameObject many times, because this can put extra work on the CPU.

This matches my project idea, because I wanted to test what happens when Unity has to spawn and remove a large amount of objects repeatedly.

Normally in Unity, I can create an object with `Instantiate()` and remove it with `Destroy()`. This is easy to use, but it can become expensive when it happens many times. For example, if a game constantly spawns bullets, projectiles, enemies, or effects, then creating and destroying every object can create performance cost.

Object pooling changes that workflow.

Instead of this:

`create object -> use object -> destroy object -> create again`

The pooling workflow is:

`create object once -> disable object -> reuse object -> return object to pool`

This is why my custom pool works by creating inactive objects at the start. When an object is needed, the pool activates it. When it is done, the pool disables it and puts it back into the queue.

Unity's garbage collection documentation also explains why this matters for memory. Temporary allocations can affect performance because the garbage collector later has to clean them up. Unity recommends reducing frequent managed heap allocations as much as possible, ideally close to `0 bytes per frame`.

This is why I included `gc_alloc_kb` in my benchmark. I did not only want to test FPS, because FPS can jump a lot. I also wanted to test frame time and GC allocation, because those show the cost more clearly.

### Why Object Pooling Is Useful

Object pooling is useful when the same type of object appears and disappears many times.

Examples are:

- bullets
- projectiles
- enemies
- particles
- temporary effects
- damage numbers
- pooled UI elements

For these kinds of objects, it often does not make sense to fully destroy them if they will be needed again soon. It is usually better to deactivate them and reuse them later.

In my project, the `stressTest.cs` script creates a very heavy version of this situation. It spawns thousands of objects, removes them again, and repeats this pattern for 500 frames. This makes it easier to compare the performance difference between normal spawning and object pooling.

### Complexity

My custom pool uses a `Queue<GameObject>`.

The setup cost is `O(n)` because the pool creates `n` objects at the start. For example, if the pool size is `10,000`, it creates `10,000` inactive objects during setup.

After setup, getting and returning objects is simpler:

- `Get()` takes one object from the queue
- `Return()` puts one object back into the queue

Queue enqueue and dequeue operations are normally `O(1)`, which means they are constant time operations. This makes the pool simple and predictable.

The trade-off is memory. The pool keeps objects alive even when they are inactive. So object pooling can improve runtime spawning cost, but it uses more memory upfront because the objects are pre-created.

### Baseline

The baseline in this project is normal Unity spawning.

The baseline uses:

- `Instantiate()` to create objects
- `Destroy()` to remove objects

This is important because a benchmark needs something to compare against. Without the baseline, I would not know if my object pool is actually better or worse.

### LeanPool

I also tested LeanPool as a third-party comparison. LeanPool is a Unity Asset Store pooling asset. I used it because it gives a comparison between my own simple custom pool and an existing pooling solution.

In the benchmark, LeanPool uses:

- `LeanPool.Spawn(prefab)`
- `LeanPool.Despawn(object)`

This allowed me to compare three methods:

- `Baseline`: normal `Instantiate()` and `Destroy()`
- `V1`: my custom queue-based object pool
- `LeanPool`: third-party pooling asset

### Sources

- Unity Learn. Introduction to Object Pooling. https://learn.unity.com/tutorial/introduction-to-object-pooling
- Unity Learn. Use object pooling to boost performance of C# scripts in Unity. https://learn.unity.com/course/design-patterns/tutorial/use-object-pooling-to-boost-performance-of-c-scripts-in-unity
- Unity Manual. Garbage collection best practices. https://docs.unity3d.com/2022.3/Documentation/Manual/performance-garbage-collection-best-practices.html
- Unity Manual. Memory Profiler module. https://docs.unity.cn/Manual/ProfilerMemory.html
- Unity Scripting API. ProfilerRecorder.StartNew. https://docs.unity.cn/2020.3/Documentation/ScriptReference/Unity.Profiling.ProfilerRecorder.StartNew.html
- Unity Asset Store. Lean Pool. https://marketplace.unity.com/packages/tools/utilities/lean-pool-35666

## 2. Implementation

### Normal Demo Scripts
- Spawner.cs
- PooledObject.cs

### Benchmark Scripts
- ObjectPool.cs
- stressTest.cs
- LeanPool


In this project, i made two ways to test Object Pooling.

The first one is a normal setup, this one show how object pooling would be used in a simple gameplay situation, like spawning bullets over time 

The second one is the benchmark setup, this is the important one since this our main analysis and will discuss the final results, because this creates a heavy stress test and saves the performance in CSV files, then we will compare the results.


### Normal Demo Setup

The normal demo setup uses the `spawner.cs` and `PooledObject.cs`

the `Spawner.cs` is used to spawn objects repeteadly based on their spawn rate. it has a UsePool checkbox, so it can switch between normal spawning and object pooling

so if usePool is off, the script will use normal instantiate method, where they spawn and delete the object.
and if usePool is on, the script will use the object pooling method from another script which is the `ObjectPool.cs`

`PooledObject.cs` is attached to the spawned object itself, it has a timer and after it finishes the object will return by itself back to the pool by using this script.

this setup help me understand how object pooling works in a normal Unity scene.


### Benchmark Setup

The benchmark setup are mainly in the `stressTest.cs` script, this is the main script used for the final testing

in this setup, instead of spawning objects slowly over time, `stressTest.cs` spawns a large amount of objects at once, removes them again and repeats that pattern until it reaches 500 frames

the performance difference is easier to see since the test is much heavier then the normal demo setup.

`ObjectPool.cs` is my custom object pool

so how it works is at start it will creates a queue of inactive objects, the amount of pre-created objects is controlled by the size value in Unity

then when an object is needed, the scripts will uses the Get() to take one object from the queue and activate the object and when the objects is done, the scripts then will use Return() to deactivate it and put back into the queue.

so instead of creating and destroying object again and again, it will reused the same objects.

`LeanPool.cs`

I also tested LeanPool because it is common third-party object pool asset, and it was also recommended as a comparison

for LeanPool, the benchmark use:

```csharp
LeanPool.Spawn(prefab);
```

to spawn an object

```csharp
LeanPool.Despawn(spawnedObjects[i]);
```

to return the object back to leanPool


### Comparison

This gives the comparison between
1. Normal unity Instantiate/Destroy -> Baseline
2. My own custom queue-based pool -> ObjectPool
3. LeanPool


## 3. Benchmarking Tool

As i explained before, our benchmarking tool here is will be the `stressTest.cs`

the benchmarking works by spawning large amount of objects at once, then it will remove them again, and repeating this pattern again for 500 frames.

```text
spawn objects -> keep them active for a few frames -> remove objects -> repeat
```

this makes the test heavy enough to compare the performance difference between normal spawning, my custom pool, and leanpool.

the benchmark records these values on every frame:

- `frame`: the current frame
- `method`: the method being tested, baseline/v1/leanpool
- `spawnAmount`: how many objects are used in the test
- `fps`: frames per second
- `frameTime_ms`: how long the frame took in milliseconds
- `gc_alloc_kb`: how much GC memory was allocated in that frame
- `isSpawned`: whether the objects are currently active or removed

At the end of the test, the script writes these results into a CSV file, which also includes:

- `AVERAGE`: average of fps, frametime, GC allocation
- `PEAK` : highest frametime and GC allocation

The benchmark script uses `ProfilerRecorder` to record `GC Allocated In Frame`, this is used because object pooling should reduce unnecessary memory allocation compared to repeatedly using instantiate() and destroy()

The benchmark stops after 500 frames so every method is tested for the same amount of time.


## 4. Test Setup

For the benchmark, i will be testing three different methods

1. The first method is the baseline. This uses normal Unity `instantiate()` to create objects and `destroy()` to remove them, this will be used for the baseline comparison point since it shows how unity performs without object pooling

2. The second method is V1, which is my own custom queue based object pool, it will uses `ObjectPool.Get()` to take an object from the pool, and `ObjectPool.Return()` to return it back to the pool

3. The third method is LeanPool, this is a third-party object pooling asset and it uses `LeanPool.Spawn()` to spawn objects and `LeanPool.Despawn()` to return them.

All methods were tested using the same scene, same prefab, same benchmark script, and same computer, it is important because the comparison should only be about the spawning method but not different test conditions

The object amounts tested were:

- `10,000`
- `30,000`
- `50,000`
- `100,000`

Each test ran for 500 frames

For the pooling tests, the pool size/preload amount was set to match the spawn amount, For example like when testing `10,000` objects, the custom object pool size and LeanPool preload were set to `10,000`

This was done so the pool already had enough objects prepared before the benchmark started.

## 5. Results And Analysis

In this section, I compare the benchmark results between `Baseline`, `V1`, and `LeanPool`.

The baseline uses normal Unity `Instantiate()` and `Destroy()`.  
V1 is my own queue-based object pool.  
LeanPool is the third-party object pooling asset.

The benchmark was tested with four spawn amounts:

- `10,000`
- `30,000`
- `50,000`
- `100,000`

For every workload, I created charts for FPS, frame time, and GC allocation.

One important thing I noticed is that FPS can be unstable in this test because the benchmark runs in spawn/remove waves. Some frames are very heavy, and some frames are lighter. Because of that, I use `frameTime_ms` as the main performance metric, because it shows more clearly how expensive each frame is.

### Summary Table

| Spawn Amount | Method | Avg FPS | Avg Frame Time (ms) | Peak Frame Time (ms) | Avg GC (KB) | Peak GC (KB) |
|---|---|---:|---:|---:|---:|---:|
| 10,000 | Baseline | 104.8 | 21.66 | 101.84 | 279.28 | 14773.68 |
| 10,000 | V1 | 128.9 | 14.62 | 44.11 | 234.00 | 7775.15 |
| 10,000 | LeanPool | 119.9 | 22.52 | 103.02 | 401.33 | 9988.39 |
| 30,000 | Baseline | 53.0 | 62.63 | 332.36 | 763.60 | 61344.34 |
| 30,000 | V1 | 51.8 | 41.12 | 121.11 | 597.28 | 18422.15 |
| 30,000 | LeanPool | 49.0 | 72.90 | 333.33 | 1057.09 | 11097.29 |
| 50,000 | Baseline | 39.3 | 96.83 | 333.33 | 3457.39 | 134988.20 |
| 50,000 | V1 | 36.6 | 72.26 | 222.88 | 3055.44 | 31764.03 |
| 50,000 | LeanPool | 28.4 | 111.60 | 333.33 | 3930.69 | 35864.33 |
| 100,000 | Baseline | 29.0 | 148.26 | 333.33 | 6875.46 | 278201.50 |
| 100,000 | V1 | 18.8 | 130.76 | 333.33 | 6037.21 | 55650.54 |
| 100,000 | LeanPool | 12.0 | 163.05 | 333.33 | 11895.95 | 60250.55 |

### 10,000 Objects

![10k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/10k_fps.png?raw=true)

![10k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/10k_frametime.png?raw=true)

![10k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/10k_gc.png?raw=true)

At `10,000` objects, V1 performed the best overall. It had the highest average FPS and the lowest average frame time. V1 had an average frame time of `14.62 ms`, while baseline had `21.66 ms` and LeanPool had `22.52 ms`.

The GC chart also shows that V1 had the lowest average GC allocation at `234.00 KB`. Baseline had `279.28 KB`, and LeanPool had `401.33 KB`.

This means that at the lowest workload, my custom pool already reduced frame time and GC allocation compared to normal `Instantiate()` / `Destroy()`.

### 30,000 Objects

![30k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_fps.png?raw=true)

![30k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_frametime.png?raw=true)

![30k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_gc.png?raw=true)

At `30,000` objects, the test became much heavier. V1 still had the best average frame time, with `41.12 ms`. Baseline had `62.63 ms`, and LeanPool had `72.90 ms`.

The FPS chart is a bit less clear here because the values jump a lot between spawn and remove frames. Even though baseline has slightly higher average FPS than V1, the frame time chart shows that V1 is more stable and has lower frame cost overall.

For GC allocation, baseline had a very large peak at `61344.34 KB`. V1 had lower average GC allocation than baseline, which supports the idea that reusing objects can reduce memory pressure.

### 50,000 Objects

![50k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_fps.png?raw=true)

![50k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_frametime.png?raw=true)

![50k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_gc.png?raw=true)

At `50,000` objects, the difference between the methods became clearer in frame time. V1 had an average frame time of `72.26 ms`, while baseline had `96.83 ms` and LeanPool had `111.60 ms`.

Baseline and LeanPool both reached peak frame times around `333.33 ms`, while V1 peaked lower at `222.88 ms`. This shows that V1 handled the heavy object waves better in this test.

The GC chart shows very large baseline spikes, especially compared to V1. Baseline reached a peak GC allocation of `134988.20 KB`, while V1 peaked at `31764.03 KB`. This is a big difference and shows that normal spawning/destruction creates much more memory pressure.

### 100,000 Objects

![100k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_fps.png?raw=true)

![100k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_frametime.png?raw=true)

![100k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_gc.png?raw=true)

At `100,000` objects, every method became very expensive. This workload is already extremely heavy for Unity because it is activating, removing, storing, and processing a very large number of GameObjects.

V1 still had the best average frame time at `130.76 ms`. Baseline had `148.26 ms`, and LeanPool had `163.05 ms`.

The peak frame time reached `333.33 ms` for all methods, which means all methods hit very heavy frame spikes at this workload. This shows that object pooling helps, but it does not remove all performance cost when the object count becomes extremely high.

The GC chart shows the biggest baseline memory spike in the whole test. Baseline reached `278201.50 KB` peak GC allocation, while V1 reached `55650.54 KB` and LeanPool reached `60250.55 KB`. This shows that pooling can greatly reduce the worst GC spikes compared to normal `Instantiate()` and `Destroy()`.

### Overall Findings

Across the tests, V1 gave the best overall result for frame time and GC allocation.

The baseline was useful because it showed the cost of normal Unity `Instantiate()` and `Destroy()`. As the spawn amount increased, the baseline created very large GC spikes.

LeanPool was useful as a third-party comparison. However, in this benchmark it was slower than my V1 pool. My explanation is that LeanPool is a more general-purpose pooling system with extra management and safety features, while my V1 pool is very simple and only does what this benchmark needs.

The main result is that object pooling improved performance compared to normal spawning and destruction, especially when looking at frame time and GC allocation. However, very high object counts like `100,000` are still expensive, even with pooling.


## 6. Extra Experiment: LeanPool Optimized

## 7. Conclusion

## 8. AI Disclosure

