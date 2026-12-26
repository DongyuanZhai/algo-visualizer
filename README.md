# Algorithm Visualizer

[Open the visualizer](https://dongyuanzhai.github.io/algo-visualizer/) · [Sorting algorithms](algorithms.js) · [Playback code](main.js)

How can two sorts make the same number of comparisons but write to the array a different number of times? This browser tool lets you replay the operations on the same 30 values.

## Try it

1. Choose **Bubble Sort** and press **Play**. Pause to step through a swap.
2. Switch to **Selection Sort**. The player resets to the same starting array, so the counts are comparable.
3. Try **Insertion Sort** or choose **New Array** for another input. Adjust the speed at any time.

Use **Space** to play or pause and **← / →** to move one step. The slider and dropdown keep their normal keyboard controls. The layout adapts to phones and follows your system's color scheme.

## What the counters mean

For a reverse-sorted input of 30 distinct values, these implementations produce the following counts.

| Algorithm | Comparisons | Array writes |
| --- | ---: | ---: |
| Bubble sort | 435 | 870 |
| Selection sort | 435 | 30 |
| Insertion sort | 435 | 870 |

A swap writes two cells. Selection sort moves the smallest remaining value directly into place. On this input it needs only 15 swaps. Bubble sort and this version of insertion sort move values past their neighbors, one swap at a time.

## How replay works

[algorithms.js](algorithms.js) sorts a copy of the input and records a sequence of `compare`, `swap`, `write` and `sorted` events. [main.js](main.js) applies new events to a cached state as the player moves forward. To step back, it replays events from the original array up to the requested step. This keeps the implementation simple at the cost of extra work when rewinding.

## Run locally or add a sort

Open [index.html](index.html) in a browser. No build step or package installation is required.

To add a sort, write a function in `algorithms.js` that returns events without changing the input. Register it in `ALGORITHMS` and add an option with the same key to the dropdown in `index.html`.
