# Unity Object Pooling Benchmark

## 1. Research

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

### 10,000 Objects

### 30,000 Objects

### 50,000 Objects

### 100,000 Objects

## 6. Extra Experiment: LeanPool Optimized

## 7. Conclusion

## 8. AI Disclosure

