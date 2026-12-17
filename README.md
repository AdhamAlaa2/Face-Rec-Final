# Face-Rec

A CNN that finds the face in a photo and says if it's Mo Salah or Margot Robbie, then draws a green box with the name.

Everything is in `convolutional_neural_network.ipynb`.

## Results (50 test photos)

| | |
|---|---|
| Accuracy | 86% |
| If it just said "Margot Robbie" every time | 88% |
| Mo Salah photos recognised | 4 of 6 |
| Margot Robbie photos recognised | 39 of 44 |

So honestly the accuracy number doesn't mean much here. There are 174 training photos of Margot and only 14 of Mo Salah, so it needs a lot more Mo Salah photos to be really good. The 4 of 6 is the number I care about.
