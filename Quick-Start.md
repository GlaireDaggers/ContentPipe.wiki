The basic gist of ContentPipe is that it isn't a standalone content pipeline - rather, it's a framework to let YOU build your own content pipeline in a way which lets you just focus on how source files are transformed into content files.

So, the first thing you should do is create a new .NET console application. To this, you should add a reference to any ContentPipe projects you need - at least ContentPipe.Core, maybe ContentPipe.Extras for some nice helper content processors, potentially even ContentPipe.FNA if you're making an FNA game or ContentPipe.Vulkan if you're making a Vulkan or MoonWorks game.

In your Program.Main function, you'll do something like this:

```csharp
using ContentPipe.Core;

public static class Program
{
    public static int Main()
    {
        // create a very simple builder which just copies all input files into the destination
        var builder = new Builder();
        builder.AddRule("*", new CopyProcessor());

        return ContentPipeAPI.Build(builder);
    }
}
```

If you build this, you will now have a very basic content pipeline CLI tool. It's not terribly useful, just copying source files into the destination, but it does work! This is the basic gist of ContentPipe - you create a set of BuildProcessors which each have an input filter they use to consume files, and which write data into the destination.

ContentPipe also supports splitting builds into two passes with two different builders - this is useful in case you want to build intermediate files, and then run another builder as a post-process pass to copy final data into the output directory.

For example, let's say we want the above pipeline to just ZIP all of the files into the destination after they're processed:

```csharp
using ContentPipe.Core;
using ContentPipe.Extras;

public static class Program
{
    public static int Main()
    {
        // create a very simple builder which just copies all input files into the destination
        var builder = new Builder();
        builder.AddRule("*", new CopyProcessor());

        // create a post-processor which takes the above intermediate files and ZIPs them into the output directory
        var postProcessor = new Builder();
        postProcessor.AddRule("*", new ArchiveProcessor("data.zip"));

        return ContentPipeAPI.Build(builder, postProcessor);
    }
}
```

Obviously this could be condensed into one step in this example, but doing it in two steps like this allows you to do arbitrary file processing in the first step before you do the final archiving step.