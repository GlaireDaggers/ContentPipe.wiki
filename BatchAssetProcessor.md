While SingleAssetProcessor covers many common cases, there are situations where there is no direct 1:1 relationship from input to output file. In these cases, BatchAssetProcessor provides a many-to-one relationship that may be a good fit.

BatchAssetProcessor works a little differently from SingleAssetProcessor in that instead of working on one file at a time, a BatchAssetProcessor first divides all input files into a set of batches, and then operates on each batch.

A custom content processor using this might look like this:

```csharp
public class MyBatchContentProcessor : BatchAssetProcessor
{
  protected override Batch[] GatherBatches(BuildInputFile[] inputFiles, BuildOptions options)
  {
    // here you would divide the inputFiles into a set of Batches which each contain a subset of input files and an output file they map to.
  }

  protected override void ProcessBatch(Batch batch, BuildOptions options)
  {
    // here you would do processing on the batch's input files, writing output data to the batch's output file path.
  }
}
```

Just like with SingleAssetProcessor, BatchAssetProcessor provides a generic variant for JSON-formatted metadata:

```csharp
public class MyBatchContentProcessorWithMetadata : BatchAssetProcessor<MyBatchContentProcessorWithMetadata.Data>
{
  public struct Data
  {
    public int x;
  }

  protected override Data DefaultMetadata => new Data { x = 0 };

  protected override Batch[] GatherBatches(BuildInputFile<Data>[] inputFiles, BuildOptions options)
  {
    // here you would divide the inputFiles into a set of Batches which each contain a subset of input files and an output file they map to.
  }

  protected override void ProcessBatch(Batch batch, BuildOptions options)
  {
    // here you would do processing on the batch's input files & metadata, writing output data to the batch's output file path.
  }
}
```

The metadata is formatted exactly the same as with SingleAssetProcessor:

```json
{
  "Default": {
    "x": 10
  }
}
```