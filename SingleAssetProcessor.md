In many cases, asset files have a direct 1:1 relationship with their output files. In these cases, SingleAssetPrcessor is a perfect fit for writing a custom content processor.

A custom content processor using it may look something like this:

```csharp
public class MyContentProcessor : SingleAssetProcessor
{
  // Allows your content processor to return what the output file extension should be for a given input file's extension
  protected override string GetOutputExtension(string inFileExtension)
  {
    return "myext";
  }

  // Allows your content processor to take an input file, and write the final content to the given output file path
  public override void Process(BuildInputFile inputFile, string outFilePath, BuildOptions options)
  {
    // write your custom file processing logic here, writing a file to 'outFilePath'
  }
}
```

If your content processor needs metadata, the generic variant SingleAssetProcessor<TMetadata> is a perfect alternative which adds support for automatically deserializing JSON-formatted metadata:

```csharp
public class MyContentProcessorWithMetadata : SingleAssetProcessor<MyContentProcessorWithMetadata.Data>
{
  public struct Data
  {
    public int x;
  }

  // here you return what the default metadata should be if no metadata file is provided
  public override Data DefaultMetadata => new Data { x = 0 };

  // Allows your content processor to return what the output file extension should be for a given input file's extension
  protected override string GetOutputExtension(string inFileExtension)
  {
    return "myext";
  }

  // Allows your content processor to take an input file path & a metadata object, and write the final content to the given output file path
  public override void Process(BuildInputFile<Data> inputFile, string outFilePath, BuildOptions options)
  {
    // write your custom file processing logic here
  }
}
```

In this case, the metadata file would be formatted something like this:

```json
{
  "Default" {
    "x": 10
  }
}
```