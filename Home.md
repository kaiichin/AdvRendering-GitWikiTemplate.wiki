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

### LeanPool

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

## 4. Test Setup

## 5. Results And Analysis

### 10,000 Objects

### 30,000 Objects

### 50,000 Objects

### 100,000 Objects

## 6. Extra Experiment: LeanPool Optimized

## 7. Conclusion

## 8. AI Disclosure

