# Data

Large dataset files are intentionally excluded from version control.

The notebook automatically downloads the official PathMNIST data through the
`medmnist` package when local arrays are unavailable.

For an optional local dataset, place these files in this directory:

```text
X_train.npy
y_train.npy
X_test.npy
y_test.npy
```

Expected image shape: `N x 28 x 28 x 3`. Labels may be stored as `N` or
`N x 1`; the loader converts them to one-dimensional arrays.

Review the [MedMNIST terms and citation guidance](https://medmnist.com/) before
redistributing dataset files.

