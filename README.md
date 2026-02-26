In the modeling process, several parameters were modified to see the result of accuracy.

In the case of a single Conv/Pool pair before flattening, it gives the lowest accuracy among all experiments, an accuracy of 0.0552 and a loss of 3.4991.

It turns out having double Conv/Pool pair before flattening gives the highest accuracy among all experiments, an accuray of 0.9680 and loss of 0.3032.

Tripling Conv/Pool pair however, results in a lower accuracy with a value of 0.8971 and a loss of 0.3578.

If we change the number of filters in the second Convolutional Layer from 32 to 64 while keeping the double Conv/Pool pair structure, we obtain a very low accuracy of 0.0566 and a loss of 3.4973

Modify the units in Dense layer from 128 to 256 while maintaing the double Conv/Pool pair structure, we obtain an accuracy of 0.9407 and a loss of 0.2319.
