# Unity Object Pooling Benchmark

## 1. Research

For this project, I researched object pooling as a Unity optimization technique

Object pooling means that objects are created before they are needed, stored somewhere, and then reused later. So instead of Unity creating and destroying the same kind of object again and again, the object can be disabled, kept in a pool, and activated again when it is needed

This fits my project because my benchmark creates and removes a large amount of objects repeatedly. In a normal Unity setup, I would use `Instantiate()` to create an object and `Destroy()` to remove it. This is easy, but it can become expensive when it happens many times. For example, in a shooter game, bullets are spawned constantly. If every bullet is created and destroyed every time, Unity has to keep doing extra work

Unity Learn explains object pooling as a way to reduce the CPU cost from rapidly creating and destroying GameObjects. Kodeco also explains that `Instantiate()` and `Destroy()` are fine in small amounts, but objects with short lifetimes can become a problem when they are created and destroyed many times per second

So instead of this:

`create object -> use object -> destroy object -> create again`

the pooling workflow becomes:

`create object once -> disable object -> reuse object -> return object to pool`

In my custom pool, the objects are created at the start and set inactive. When an object is needed, the pool activates it. When the object is done, it gets disabled and placed back into the queue. Also in Unity's garbage collection documentation also explains why this matters. Temporary allocations can affect performance because the garbage collector has to clean them later. Unity recommends reducing frequent managed heap allocations as much as possible, ideally close to `0 bytes per frame`

Because of that, I did not only measure FPS. I also measured `frameTime_ms` and `gc_alloc_kb`, because FPS can jump around a lot. Frame time and GC allocation show the performance cost more clearly

### Why object pooling is useful

Object pooling is useful when the same object type appears and disappears many times

Examples are:

- bullets
- projectiles
- enemies
- particles
- temporary effects
- damage numbers
- UI elements that are reused

For these objects, destroying them fully does not always make sense, because the game will probably need the same object again soon

In my project, `stressTest.cs` creates a heavier version of this situation. It spawns thousands of objects, removes them again, and repeats this for 500 frames. This makes the performance difference easier to see

### Complexity

My custom pool uses a `Queue<GameObject>`

The setup cost is `O(n)` because the pool creates `n` objects at the start. For example, if the pool size is `10,000`, it creates `10,000` inactive objects before the test starts

After that, using the pool is simpler:

- `Get()` takes one object from the queue
- `Return()` puts one object back into the queue

Queue enqueue and dequeue operations are normally `O(1)`, so getting and returning objects should be constant time

The trade-off is memory. The pool keeps objects alive even when they are inactive. So object pooling can reduce runtime spawning cost, but it uses more memory upfront because the objects are already created

### Baseline

The baseline in this project is normal Unity spawning

The baseline uses:

- `Instantiate()` to create objects
- `Destroy()` to remove objects

I need this baseline because without it, I cannot tell if my object pool is actually better or worse

### LeanPool

I also tested LeanPool as a third-party comparison. LeanPool is a free pooling asset from the Unity Asset Store

In the benchmark, LeanPool uses:

- `LeanPool.Spawn(prefab)`
- `LeanPool.Despawn(object)`

This gives me three methods to compare:

- `Baseline`: normal `Instantiate()` and `Destroy()`
- `V1`: my custom queue-based object pool
- `LeanPool`: third-party object pooling asset

### Sources

- Unity Learn. Introduction to Object Pooling. https://learn.unity.com/course/planning-for-top-performance-companion-toolkit/tutorial/introduction-to-object-pooling
- Kodeco. Object Pooling in Unity. https://www.kodeco.com/847-object-pooling-in-unity#toc-anchor-001
- YouTube tutorial used during early research. https://www.youtube.com/watch?v=ham_w48aRJ4
- Unity Manual. Garbage collector overview. https://docs.unity3d.com/6000.3/Documentation/Manual/performance-garbage-collector.html
- Unity. How to use Unity's memory profiling tools. https://unity.com/how-to/use-memory-profiling-unity#memory-profiling
- Unity Asset Store. Lean Pool. https://assetstore.unity.com/packages/tools/utilities/lean-pool-35666

## 2. Implementation

### Scripts used

Normal demo scripts:

- `Spawner.cs`
- `PooledObject.cs`

Benchmark scripts:

- `ObjectPool.cs`
- `stressTest.cs`
- LeanPool

In this project, I made two ways to test object pooling

The first one is a normal demo setup. This shows how object pooling could be used in a simple gameplay situation, for example spawning bullets over time and the second one is the benchmark setup. This is the main setup for the final analysis, because it creates a heavier stress test and saves the performance results into CSV files

### Normal demo setup

The normal demo setup uses `Spawner.cs` and `PooledObject.cs`. Then `Spawner.cs` spawns objects repeatedly based on the spawn rate. It has a `Use Pool` checkbox, so I can switch between normal spawning and object pooling

If `Use Pool` is off, the script uses the normal Unity way:

`Instantiate()` -> spawn object  
`Destroy()` -> remove object

If `Use Pool` is on, the script uses my custom object pool from `ObjectPool.cs`

`PooledObject.cs` is attached to the spawned object itself. It has a timer, and when the timer finishes, the object returns itself back to the pool

This setup helped me understand how object pooling works in a normal Unity scene

### Benchmark setup

The benchmark setup mainly uses `stressTest.cs`. This is the script I used for the final testing

Instead of spawning objects slowly over time, `stressTest.cs` spawns a large amount of objects at once. Then it removes them again and repeats the pattern until the test reaches 500 frames. This makes the performance difference easier to see, because the benchmark is much heavier than the normal demo setup

The benchmark also has settings in the Unity Inspector, such as:

- `prefab`
- `spawnAmount`
- `usePool`
- `useLeanPool`

This makes it easier to reuse the same benchmark script for different tests

### Custom object pool

`ObjectPool.cs` is my custom object pool

At the start, it creates a queue of inactive objects. The amount of pre-created objects is controlled by the `size` value in Unity

- When an object is needed, the script uses `Get()` to take one object from the queue and activate it
- When the object is done, the script uses `Return()` to deactivate it and put it back into the queue

So instead of creating and destroying objects again and again, it reuses the same objects

### LeanPool

I also tested LeanPool because it is a common Unity pooling asset, and it was recommended as a comparison

For LeanPool, the benchmark uses:

```csharp
LeanPool.Spawn(prefab);
```
to spawn an object, and:

```csharp
LeanPool.Despawn(spawnedObjects[i]);
```
to return the object back to LeanPool

This gives me a comparison between my own simple pool and an existing pooling asset

### Comparison
The final benchmark compares three methods:
1. Normal Unity Instantiate() / Destroy() -> Baseline
2. My own queue-based pool -> V1 / ObjectPool
3. LeanPool -> third party pool comparison

## 3. Benchmarking tool

The main benchmarking tool for this project is `stressTest.cs`. The benchmark works by spawning a large amount of objects at once, keeping them active for a few frames, removing them again, and then repeating the same pattern for 500 frames

```text
spawn objects -> keep them active for a few frames -> remove objects -> repeat
```

This makes the test heavy enough to compare the performance difference between normal spawning, my custom pool, and LeanPool

The benchmark records these values every frame:
- frame: the current benchmark frame
- method: the method being tested, such as baseline, v1, or leanpool
- spawnAmount: how many objects are used in the test
- fps: frames per second
- frameTime_ms: how long the frame took in milliseconds
- gc_alloc_kb: how much GC memory was allocated in that frame
- isSpawned: whether the objects are currently active or already removed

At the end of the test, the script writes the results into a CSV file. The CSV also includes summary rows:
- AVERAGE: average FPS, average frame time, and average GC allocation
- PEAK: highest frame time and highest GC allocation

The benchmark uses ProfilerRecorder to record GC Allocated In Frame. I used this because object pooling should reduce unnecessary memory allocation compared to repeatedly using Instantiate() and Destroy().

The benchmark stops after 500 frames, so every method is tested for the same amount of time.

## 4. Test setup

For the benchmark, I tested three different methods

1. The first method is the baseline. This uses normal Unity `Instantiate()` to create objects and `Destroy()` to remove them. I used this as the comparison point, because it shows how Unity performs without object pooling

2. The second method is V1, which is my own queue-based object pool. It uses `ObjectPool.Get()` to take an object from the pool, and `ObjectPool.Return()` to return it back to the pool

3. The third method is LeanPool. This is a third-party object pooling asset. It uses `LeanPool.Spawn()` to spawn objects and `LeanPool.Despawn()` to return them

All methods were tested with the same scene, same prefab, same benchmark script, and same computer. This is important because the comparison should only be about the spawning method, not different test conditions

The object amounts tested were:

- `10,000`
- `30,000`
- `50,000`
- `100,000`

Each test ran for 500 frames

For the pooling tests, the pool size or preload amount was set to match the spawn amount. For example, when testing `10,000` objects, the custom object pool size and LeanPool preload were also set to `10,000`. This was done so the pool already had enough objects prepared before the benchmark started

## 5. Results and analysis

In this section, I compare the benchmark results between `Baseline`, `V1`, and `LeanPool`

The benchmark was tested with four spawn amounts:

- `10,000`
- `30,000`
- `50,000`
- `100,000`

For every workload, I made charts for FPS, frame time, and GC allocation

One thing I noticed is that FPS is not always the clearest value in this benchmark. The test runs in waves, so some frames spawn many objects and some frames remove them. Because of that, FPS can jump a lot

For the main analysis, I focus more on `frameTime_ms` and `gc_alloc_kb`

`frameTime_ms` shows how expensive each frame is. Lower frame time means Unity spent less time processing that frame

`gc_alloc_kb` shows how much memory was allocated in that frame. This is important for object pooling, because one of the goals is to reduce unnecessary allocations from repeatedly using `Instantiate()` and `Destroy()`

### Summary tables

#### Average frame time (ms)

| Method | 10,000 | 30,000 | 50,000 | 100,000 |
|---|---:|---:|---:|---:|
| Baseline | 21.66 | 62.63 | 96.83 | 148.26 |
| V1 | 14.62 | 41.12 | 72.26 | 130.76 |
| LeanPool | 22.52 | 72.90 | 111.60 | 163.05 |

#### Average GC allocation (KB)

| Method | 10,000 | 30,000 | 50,000 | 100,000 |
|---|---:|---:|---:|---:|
| Baseline | 279.28 | 763.60 | 3457.39 | 6875.46 |
| V1 | 234.00 | 597.28 | 3055.44 | 6037.21 |
| LeanPool | 401.33 | 1057.09 | 3930.69 | 11895.95 |

#### Average FPS

| Method | 10,000 | 30,000 | 50,000 | 100,000 |
|---|---:|---:|---:|---:|
| Baseline | 104.8 | 53.0 | 39.3 | 29.0 |
| V1 | 128.9 | 51.8 | 36.6 | 18.8 |
| LeanPool | 119.9 | 49.0 | 28.4 | 12.0 |

#### Peak frame time (ms)

| Method | 10,000 | 30,000 | 50,000 | 100,000 |
|---|---:|---:|---:|---:|
| Baseline | 101.84 | 332.36 | 333.33 | 333.33 |
| V1 | 44.11 | 121.11 | 222.88 | 333.33 |
| LeanPool | 103.02 | 333.33 | 333.33 | 333.33 |

#### Peak GC allocation (KB)

| Method | 10,000 | 30,000 | 50,000 | 100,000 |
|---|---:|---:|---:|---:|
| Baseline | 14773.68 | 61344.34 | 134988.20 | 278201.50 |
| V1 | 7775.15 | 18422.15 | 31764.03 | 55650.54 |
| LeanPool | 9988.39 | 11097.29 | 35864.33 | 60250.55 |

### 10,000 objects

![10k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/10k_fps.png?raw=true)

![10k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/10k_frametime.png?raw=true)

![10k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/10k_gc.png?raw=true)

At `10,000` objects, V1 performed the best overall. V1 had an average frame time of `14.62 ms`, while baseline had `21.66 ms` and LeanPool had `22.52 ms`. V1 also had the lowest average GC allocation at `234.00 KB`

My explanation is that V1 is very simple. It only takes an object from the queue and returns it later. Baseline still has to create and destroy objects, while LeanPool has more general pooling features around it

### 30,000 objects

![30k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_fps.png?raw=true)

![30k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_frametime.png?raw=true)

![30k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_gc.png?raw=true)

At `30,000` objects, the benchmark became much heavier

V1 still had the best average frame time with `41.12 ms`. Baseline had `62.63 ms`, and LeanPool had `72.90 ms`. For GC allocation, baseline had a very large peak at `61344.34 KB`. V1 had a lower average GC allocation than baseline, which supports the idea that reusing objects can reduce memory pressure. LeanPool had the lowest peak GC here, but its average frame time was worse. So LeanPool reduced one type of spike, but it did not make the test faster overall

### 50,000 objects

![50k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_fps.png?raw=true)

![50k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_frametime.png?raw=true)

![50k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_gc.png?raw=true)

At `50,000` objects, the difference became easier to see

V1 had an average frame time of `72.26 ms`. Baseline had `96.83 ms`, and LeanPool had `111.60 ms`. Baseline and LeanPool both reached peak frame times around `333.33 ms`, while V1 peaked lower at `222.88 ms`. This means V1 handled the heavy waves better in this test. The GC chart also shows why pooling helps. Baseline reached a peak GC allocation of `134988.20 KB`, while V1 peaked at `31764.03 KB`. Normal spawning and destroying created much larger memory spikes.

### 100,000 objects

![100k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_fps.png?raw=true)

![100k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_frametime.png?raw=true)

![100k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_gc.png?raw=true)

At `100,000` objects, every method became very expensive

V1 still had the best average frame time at `130.76 ms`. Baseline had `148.26 ms`, and LeanPool had `163.05 ms`. The peak frame time reached `333.33 ms` for all methods. This shows that object pooling helps, but it does not remove all performance cost when the object count becomes extremely high. The GC result is the clearest part here. Baseline reached `278201.50 KB` peak GC allocation. V1 reached `55650.54 KB`, and LeanPool reached `60250.55 KB`.

So even though V1 was still heavy at `100,000` objects, it reduced the worst GC spike a lot compared to baseline.

### Overall findings

Across the tests, V1 gave the best overall result for frame time and GC allocation.

- The baseline was useful because it showed the cost of normal Unity `Instantiate()` and `Destroy()`. As the object amount increased, the baseline created very large GC spikes
- V1 improved the result because it reused objects instead of creating and destroying them every time. Since the pool already had objects prepared, the benchmark mostly used `Get()` and `Return()` instead of constantly allocating new objects
- LeanPool was useful as a comparison, but in this benchmark it was slower than V1. This does not mean LeanPool is bad. It means that for this specific stress test, my simple pool had less overhead. LeanPool is a more general system with extra features and safety, while V1 only does the simple queue reuse that this test needs

The main conclusion from the results is that object pooling can reduce frame time and GC allocation compared to normal spawning and destruction. The improvement becomes more obvious when the object count gets higher. However, very high object counts like `100,000` are still expensive, even with pooling

## 6. Extra Experiment: LeanPool Optimized

## 7. Conclusion

## 8. AI Disclosure

