## Detect overlapping captions in a rational time base

Returns [accepted, overlapping cue count, first overlap index, cue-track span in seconds]. Some subtitle tracks allow overlaps; the caller chooses the policy. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `spoonbill-demo.blyx`.
2. Type `blyx-spoonbill-demo` and select **Spoonbill — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
0
1
1
2
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-spoonbill)
