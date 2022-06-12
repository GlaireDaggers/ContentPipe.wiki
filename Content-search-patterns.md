Whenever you add a rule to a builder, you pass a search pattern string and a BuildProcessor to associate with files matching that string.
This search pattern has a couple of wildcards you can use:

|Wildcard|Behavior|
|---|---|
|`*`|Matches zero or more characters in the filepath|
|`?`|Matches zero or one character in the filepath|

For example, `*.png` matches all files which end with the `.png` extension. Meanwhile, `images/*.png` matches everything in the `images` folder matching the `.png` extension.

There are a few overloads for AddRule:

```csharp
Builder.AddRule(string searchPattern, BuildProcessor processor); // passes all files matching search pattern to processor
Builder.AddRule(string searchPattern, SearchOptions searchOptions, BuildProcessor processor); // passes all files matching search pattern to processor, using the given directory recursion behavior
Builder.AddRule(Matcher matcher, BuildProcessor processor); // passes all files matching given Matcher to processor
```

The last one allows a Matcher to be passed in. A Matcher is just an object containing a search pattern, an *exclude* pattern, and a directory recursion setting. This allows you to customize behavior a bit more, for example by creating a matcher which matches some files, but excludes others. For instance:

```csharp
var matcher = new Matcher("*.png", "*.pack.png"); // creates a matcher which matches everything ending in .png, UNLESS it ends in .pack.png
```