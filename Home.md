# Unity Object Pooling Benchmark

## 1. Research

For this project, I researched object pooling as a Unity optimization technique

Object pooling means objects are created before they are needed, stored somewhere, and reused later. So instead of Unity creating and destroying the same type of object again and again, the object can be disabled, kept in a pool, and activated again when it is needed

This fits my project because my benchmark creates and removes a large amount of objects repeatedly. In a normal Unity setup, I would use `Instantiate()` to create an object and `Destroy()` to remove it. This is easy to use, but it can become expensive when it happens many times. For example, in a shooter game, bullets are spawned constantly. If every bullet is created and destroyed every time, Unity has to keep doing extra work

Unity Learn explains object pooling as a way to reduce the CPU cost from rapidly creating and destroying GameObjects. Kodeco also explains that `Instantiate()` and `Destroy()` are fine in small amounts, but objects with short lifetimes can become a problem when they are created and destroyed many times per second

So instead of this:

`create object -> use object -> destroy object -> create again`

the pooling workflow becomes:

`create object once -> disable object -> reuse object -> return object to pool`

In my custom pool, the objects are created at the start and set inactive. When an object is needed, the pool activates it. When the object is done, it gets disabled and placed back into the queue

Unity garbage collection documentation also explains why this matters. When Unity keeps creating temporary objects, those objects still use memory, even if they are only needed for a short time. After they are no longer used, the garbage collector has to clean that memory later. If this happens too often, the cleanup can cause frame spikes or stutter. Because of that, Unity recommends reducing frequent managed heap allocations as much as possible, ideally close to `0 bytes per frame`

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

I also tested LeanPool as a third party comparison. LeanPool is a free pooling asset from the Unity Asset Store

In the benchmark, LeanPool uses:

- `LeanPool.Spawn(prefab)`
- `LeanPool.Despawn(object)`

This gives me three methods to compare:

- `Baseline`: normal `Instantiate()` and `Destroy()`
- `V1`: my custom queue-based object pool
- `LeanPool`: third party object pooling asset

### Sources

- Unity Learn. Introduction to Object Pooling. https://learn.unity.com/course/planning-for-top-performance-companion-toolkit/tutorial/introduction-to-object-pooling
- Kodeco. Object Pooling in Unity. https://www.kodeco.com/847-object-pooling-in-unity#toc-anchor-001
- Unity Manual. Garbage collector overview. https://docs.unity3d.com/6000.3/Documentation/Manual/performance-garbage-collector.html
- Unity Scripting API. `ProfilerRecorder`. https://docs.unity3d.com/6000.3/Documentation/ScriptReference/Unity.Profiling.ProfilerRecorder.html
- Unity Asset Store. Lean Pool. https://assetstore.unity.com/packages/tools/utilities/lean-pool-35666

## 2. Implementation

### Scripts used

Normal demo scripts:

- `Spawner.cs`
- `PooledObject.cs`

Benchmark scripts:

- `ObjectPool.cs`
- `stressTest.cs`
- `LeanPool`

In this project, I made two setups to test object pooling

- The first one is a normal demo setup. This shows how object pooling could be used in a simple gameplay situation, for example spawning bullets over time
- The second one is the benchmark setup. This is the main setup for the final analysis, because it creates a heavier stress test and saves the performance results into CSV files

### Normal demo setup

The normal demo setup uses `Spawner.cs` and `PooledObject.cs`

`Spawner.cs` spawns objects repeatedly based on the spawn rate. It has a `Use Pool` checkbox, so I can switch between normal spawning and object pooling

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

I used a queue because the objects in the pool are all the same type. For this benchmark, it does not matter which exact object gets reused, as long as the pool gives me one inactive object. The queue makes this simple because `Get()` takes one object from the front, and `Return()` puts it back at the end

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

1. Normal Unity `Instantiate()` / `Destroy()` -> Baseline
2. My own queue-based pool -> V1 / ObjectPool
3. LeanPool -> third party pool comparison

## 3. Benchmarking tool

The main benchmarking tool for this project is `stressTest.cs`

The benchmark works by spawning a large amount of objects at once, keeping them active for a few frames, removing them again, and then repeating the same pattern for 500 frames

```text
spawn objects -> keep them active for a few frames -> remove objects -> repeat
```

This makes the test heavy enough to compare the performance difference between normal spawning, my custom pool, and LeanPool

The benchmark records these values every frame:

- `frame`: the current benchmark frame
- `method`: the method being tested, such as baseline, v1, or leanpool
- `spawnAmount`: how many objects are used in the test
- `fps`: frames per second
- `frameTime_ms`: how long the frame took in milliseconds
- `gc_alloc_kb`: how much GC memory was allocated in that frame
- `isSpawned`: whether the objects are currently active or already removed

At the end of the test, the script writes the results into a CSV file. The CSV also includes summary rows:

- `AVERAGE`: average FPS, average frame time, and average GC allocation
- `PEAK`: highest frame time and highest GC allocation

The benchmark uses `ProfilerRecorder` to record `GC Allocated In Frame`. I used this because object pooling should reduce unnecessary memory allocation compared to repeatedly using `Instantiate()` and `Destroy()`

The benchmark stops after 500 frames, so every method is tested for the same amount of time

## 4. Test setup

For the benchmark, I tested three different methods

1. The first method is the baseline. This uses normal Unity `Instantiate()` to create objects and `Destroy()` to remove them. I used this as the comparison point, because it shows how Unity performs without object pooling
2. The second method is V1, which is my own queue-based object pool. It uses `ObjectPool.Get()` to take an object from the pool, and `ObjectPool.Return()` to return it back to the pool
3. The third method is LeanPool. This is a third party object pooling asset. It uses `LeanPool.Spawn()` to spawn objects and `LeanPool.Despawn()` to return them

All methods were tested with the same scene, same prefab, same benchmark script, and same computer. This is important because the comparison should only be about the spawning method, not different test conditions

The object amounts tested were:

- `10,000`
- `30,000`
- `50,000`
- `100,000`

Each test ran for 500 frames

For the pooling tests, the pool size or preload amount was set to match the spawn amount. For example, when testing `10,000` objects, the custom object pool size and LeanPool preload were also set to `10,000`

This was done so the pool already had enough objects prepared before the benchmark started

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

- `frameTime_ms` shows how expensive each frame is. Lower frame time means Unity spent less time processing that frame
- `gc_alloc_kb` shows how much memory was allocated in that frame. This is important for object pooling, because one of the goals is to reduce unnecessary allocations from repeatedly using `Instantiate()` and `Destroy()`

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

At `10,000` objects, V1 performed the best overall

V1 had an average frame time of `14.62 ms`, while baseline had `21.66 ms` and LeanPool had `22.52 ms`. V1 also had the lowest average GC allocation at `234.00 KB`

My explanation is that V1 is very simple. It only takes an object from the queue and returns it later. Baseline still has to create and destroy objects, while LeanPool has more general pooling features around it

### 30,000 objects

![30k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_fps.png?raw=true)

![30k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_frametime.png?raw=true)

![30k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/30k_gc.png?raw=true)

At `30,000` objects, the benchmark became much heavier

V1 still had the best average frame time with `41.12 ms`. Baseline had `62.63 ms`, and LeanPool had `72.90 ms`

For GC allocation, baseline had a very large peak at `61344.34 KB`. V1 had a lower average GC allocation than baseline, which supports the idea that reusing objects can reduce memory pressure. 

LeanPool had the lowest peak GC here, but its average frame time was worse. So LeanPool reduced one type of spike, but it did not make the test faster overall

### 50,000 objects

![50k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_fps.png?raw=true)

![50k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_frametime.png?raw=true)

![50k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/50k_gc.png?raw=true)

At `50,000` objects, the difference became easier to see

V1 had an average frame time of `72.26 ms`. Baseline had `96.83 ms`, and LeanPool had `111.60 ms`

Baseline and LeanPool both reached peak frame times around `333.33 ms`, while V1 peaked lower at `222.88 ms`. This means V1 handled the heavy waves better in this test

The GC chart also shows why pooling helps. Baseline reached a peak GC allocation of `134988.20 KB`, while V1 peaked at `31764.03 KB`. Normal spawning and destroying created much larger memory spikes

### 100,000 objects

![100k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_fps.png?raw=true)

![100k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_frametime.png?raw=true)

![100k GC Allocation](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/100k_gc.png?raw=true)

At `100,000` objects, every method became very expensive

V1 still had the best average frame time at `130.76 ms`. Baseline had `148.26 ms`, and LeanPool had `163.05 ms`.

The peak frame time reached `333.33 ms` for all methods. This shows that object pooling helps, but it does not remove all performance cost when the object count becomes extremely high

The GC result is the clearest part here. Baseline reached `278201.50 KB` peak GC allocation. V1 reached `55650.54 KB`, and LeanPool reached `60250.55 KB`

So even though V1 was still heavy at `100,000` objects, it reduced the worst GC spike a lot compared to baseline

### Overall findings

Across the tests, V1 gave the best overall result for frame time and GC allocation

The baseline was useful because it showed the cost of normal Unity `Instantiate()` and `Destroy()`. As the object amount increased, the baseline created very large GC spikes. V1 improved the result because it reused objects instead of creating and destroying them every time. Since the pool already had objects prepared, the benchmark mostly used `Get()` and `Return()` instead of constantly allocating new objects. LeanPool was useful as a comparison, but in this benchmark it was slower than V1. This does not mean LeanPool is bad. It means that for this specific stress test, my simple pool had less overhead. LeanPool is a more general system with extra features and safety, while V1 only does the simple queue reuse that this test needs.

The main conclusion from the results is that object pooling can reduce frame time and GC allocation compared to normal spawning and destruction. The improvement becomes more obvious when the object count gets higher. However, very high object counts like `100,000` are still expensive, even with pooling.

## 6. Extra Experiment: Unity built-in ObjectPool

After the first benchmark, I wanted to try one more object pooling method. My V1 pool uses a normal `Queue<GameObject>`, so I wanted to see what happens if I use another pooling system

For this, I used Unity's built-in `ObjectPool<T>` from `UnityEngine.Pool`

I found this from Unity Learn and the Unity Scripting API. Unity Learn explains that Unity has a built-in object pooling system from Unity 2021 and later. The API documentation also explains that `ObjectPool<T>` is stack based. It uses `Get()` to take an object from the pool and `Release()` to return it. So I thought this was a good extra experiment because it is different from my own queue-based pool and also different from LeanPool.

With this, I can compare:

- my own custom queue pool
- Unity's built-in ObjectPool
- LeanPool
- normal `Instantiate()` and `Destroy()`

I also used Unity's garbage collector documentation here because one of the goals of object pooling is to reduce unnecessary allocations. That is why I still compare `gc_alloc_kb`, not only FPS and frame time

### What I changed

For this experiment, I added a new script called `UnityObjectPool.cs`

This script uses Unity's built-in `ObjectPool<GameObject>`

The pool creates objects at the start, then the benchmark can reuse those objects during the test

In `stressTest.cs`, I added one more checkbox called `Use Unity Pool`

For this test, the setup was:

- `Use Pool` checked
- `Use Unity Pool` checked
- `Use Lean Pool` unchecked

The pool size was matched with the spawn amount. For example, when testing `10,000` objects, the Unity pool size was also set to `10,000`

### UnityPool results

| Spawn Amount | Avg FPS | Avg Frame Time (ms) | Avg GC (KB) | Peak Frame Time (ms) | Peak GC (KB) |
|---|---:|---:|---:|---:|---:|
| 10,000 | 105.7 | 15.41 | 235.85 | 45.14 | 8750.50 |
| 30,000 | 71.4 | 42.21 | 565.12 | 131.53 | 8979.93 |
| 50,000 | 43.1 | 74.39 | 3054.78 | 223.77 | 31759.86 |
| 100,000 | 17.5 | 141.46 | 6387.44 | 333.33 | 55648.18 |

### Charts

![UnityPool 10k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_10k_fps.png?raw=true)

![UnityPool 10k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_10k_frametime.png?raw=true)

![UnityPool 10k GC](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_10k_gc.png?raw=true)

![UnityPool 30k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_30k_fps.png?raw=true)

![UnityPool 30k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_30k_frametime.png?raw=true)

![UnityPool 30k GC](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_30k_gc.png?raw=true)

![UnityPool 50k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_50k_fps.png?raw=true)

![UnityPool 50k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_50k_frametime.png?raw=true)

![UnityPool 50k GC](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_50k_gc.png?raw=true)

![UnityPool 100k FPS](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_100k_fps.png?raw=true)

![UnityPool 100k Frame Time](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_100k_frametime.png?raw=true)

![UnityPool 100k GC](https://github.com/kaiichin/AdvRendering-GitWikiTemplate/blob/main/Graphs%20and%20Images/unitypool_100k_gc.png?raw=true)

### Analysis

UnityPool performed much better than the baseline and LeanPool in this extra test. The result was also very close to my V1 pool

- At `10,000` objects, V1 had an average frame time of `14.62 ms`, while UnityPool had `15.41 ms`. This is very close. UnityPool did not beat V1, but it was still much better than the baseline, which had `21.66 ms`
- At `30,000` objects, UnityPool had `42.21 ms` average frame time, while V1 had `41.12 ms`. Again, the result is very close. UnityPool also had lower average GC allocation than V1 in this test, with `565.12 KB` compared to V1's `597.28 KB`
- At `50,000` objects, UnityPool had `74.39 ms`, and V1 had `72.26 ms`. The difference is still small. The GC allocation was almost the same too
- At `100,000` objects, V1 was clearly better for frame time. V1 had `130.76 ms`, while UnityPool had `141.46 ms`. But UnityPool was still better than baseline and LeanPool

My conclusion from this experiment is that Unity's built-in ObjectPool is a good pooling method, and it proves the same idea as my V1 pool: reusing objects is better than constantly using `Instantiate()` and `Destroy()`

However, my V1 pool was still slightly faster overall. My explanation is that V1 is very simple. It only uses a queue with `Get()` and `Return()`. Unity's `ObjectPool<T>` is more general and uses callbacks for create, get, release, and destroy. That makes it more flexible, but it can also add a small amount of overhead

I think this extra test is useful because it shows that a built-in or more general solution is not always automatically faster in every benchmark. The result depends on the implementation and the test situation

From this experiment, I think Unity's built-in ObjectPool is a good pooling method. It supports the same idea as my V1 pool, which is that reusing objects is better than constantly using `Instantiate()` and `Destroy()`.

However, my V1 pool was still slightly faster overall. My explanation is that V1 is very simple. It only uses a queue with `Get()` and `Return()`. Unity's `ObjectPool<T>` is more general because it uses callbacks for create, get, release, and destroy. That makes it more flexible, but it can also add a bit of overhead.

So for this benchmark, UnityPool was good, but my simple V1 pool still performed slightly better. I think this shows that a built-in solution is not always automatically the fastest option for every test. The result depends on how the pool is implemented and what the benchmark is doing.

### Sources used for this experiment

- Unity Learn. Use object pooling to boost performance of C# scripts in Unity. https://learn.unity.com/course/design-patterns-unity-6/tutorial/use-object-pooling-to-boost-performance-of-c-scripts-in-unity
- Unity Scripting API. `ObjectPool<T>`. https://docs.unity3d.com/6000.3/Documentation/ScriptReference/Pool.ObjectPool_1.html
- Unity Manual. Garbage collector overview. https://docs.unity3d.com/6000.3/Documentation/Manual/performance-garbage-collector.html

## 7. Conclusion

The goal of this project was to test if object pooling can improve performance when Unity has to spawn and remove a large amount of objects repeatedly

From the benchmark results, object pooling did improve the performance compared to normal `Instantiate()` and `Destroy()`. My custom V1 pool had the best overall result in the main benchmark. It had lower frame time and lower GC allocation compared to the baseline in most tests. This makes sense because V1 reuses objects from a queue instead of creating and destroying them every time

LeanPool was useful as a comparison, but in my benchmark it was slower than my custom V1 pool. I do not think this means LeanPool is bad. I think it means that LeanPool is a more general pooling system with more features, while my V1 pool is very simple and only does what this benchmark needs

The extra Unity ObjectPool experiment also showed useful results. Unity's built-in `ObjectPool<T>` performed close to my V1 pool and much better than the baseline. This supports the same conclusion: reusing objects helps reduce performance cost

The biggest thing I learned is that optimization should be tested instead of assumed. Object pooling usually helps, but the result still depends on the implementation, the object amount, and what the benchmark is actually doing

For future improvements, I could test this in a more real gameplay scene, for example with moving bullets, enemies, collisions, or particle effects. I could also test memory usage more deeply with Unity's Memory Profiler

## 8. AI Disclosure

I used AI tools during this project as a learning and writing support tool.

AI helped me with:

- understanding the object pooling scripts 
- planning the benchmark structure
- explaining Unity concepts 
- improving the wording of the GitHub Wiki

The code and benchmark results were still created and reviewed by me. I ran the Unity tests myself, collected the CSV files, made the charts, and checked the results before writing the analysis

I also made sure that I understood the code that was used in the project, especially how the custom pool, LeanPool, Unity ObjectPool, and `stressTest.cs` connect together