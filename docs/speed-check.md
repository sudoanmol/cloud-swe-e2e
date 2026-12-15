# iOS Speed Check

Common sorting algorithms and their time/space complexity.

| Algorithm      | Best       | Average    | Worst      | Space    |
| -------------- | ---------- | ---------- | ---------- | -------- |
| Quicksort      | O(n log n) | O(n log n) | O(n²)      | O(log n) |
| Merge sort     | O(n log n) | O(n log n) | O(n log n) | O(n)     |
| Heap sort      | O(n log n) | O(n log n) | O(n log n) | O(1)     |
| Insertion sort | O(n)       | O(n²)      | O(n²)      | O(1)     |
| Bubble sort    | O(n)       | O(n²)      | O(n²)      | O(1)     |

## Quicksort (TypeScript)

```ts
/**
 * In-place quicksort using Lomuto partitioning
 * with a median-of-three pivot.
 */
export function quicksort<T>(
  arr: T[],
  compare: (a: T, b: T) => number = (a, b) => (a < b ? -1 : a > b ? 1 : 0),
  lo = 0,
  hi = arr.length - 1,
): T[] {
  if (lo >= hi) return arr;
  const mid = lo + ((hi - lo) >> 1);
  // Order lo, mid, hi so that arr[mid] holds the median.
  if (compare(arr[mid], arr[lo]) < 0) [arr[mid], arr[lo]] = [arr[lo], arr[mid]];
  if (compare(arr[hi], arr[lo]) < 0) [arr[hi], arr[lo]] = [arr[lo], arr[hi]];
  if (compare(arr[hi], arr[mid]) < 0) [arr[hi], arr[mid]] = [arr[mid], arr[hi]];
  [arr[mid], arr[hi]] = [arr[hi], arr[mid]];
  const pivot = arr[hi];
  let i = lo;
  for (let j = lo; j < hi; j++) {
    if (compare(arr[j], pivot) < 0) {
      [arr[i], arr[j]] = [arr[j], arr[i]];
      i++;
    }
  }
  [arr[i], arr[hi]] = [arr[hi], arr[i]];
  quicksort(arr, compare, lo, i - 1);
  quicksort(arr, compare, i + 1, hi);
  return arr;
}
```

Checked from the iOS app.
