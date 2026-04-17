A single value is a scaler value- 0 dimensional values like age = 20.

Just a single point in a space. Scaler has a magnitude/size but no directions.

---

Vector is a an ORDERED LIST of numbers. In physics it represents the magnitude and a single direction.

In terms of data it represents the attributes of a single object.

One row of a csv file.

GPS location is an object and the value of Latitude, Longitude are the vector values.

features = [x1,x2,x3....]

---

A matrics is a grid of numbers arranged in rows and columns. It has two dimensions, and indexed by [row,col]

Allows to track multiple vectors at the same time.

Entire csv file is an example.

---

Tensor is a generalization.

Scaler : Just a number : 0-D Tensor (Rank 0)

Vector :List of ordered numbers : 1-D Tensor (Rank 1)

Matrics : Grid of numbers : 2-D Tensor (Rank 2)

Tensor : Cube/Hypercube : 3-D or higher dimensions

An image can be an example of a Tensor : It has height _ width _ RGB channel values.

Here the rank means the number of axis requires to locate a perticular value.

A scaler value does not required any axis, A vector requires one axis, so on and so forth.

---

A sentence like "The cat sat" with 768 dimension can be a 2D tensor.

Sentence = matrics[3 words , 768 dimensions]

Now if we have 8 such sentences , then it can be a batch of [8,3,768] which is a 3-D Tensor.

Similarly we can process each sentence with multihead : Example attention = [8,12,3,64] which creates a 4-D Tensor.

Here the shape of tensors are crusial. It shows how many dimensions we are working wtih and how large are they.

---

With matrixs we can store the data, it is also a TRANSFORMATION (single vector IN - multiple vectors OUT).

Common trasformations are : Scale, Stretch, Rotate, Reflect, Project. etc.

---

Why GPUs ?

CPUs are annoying slow. Rule of thumb is ML is mostly large scaled arithmatic calculations (addition and subtraction or bit manipulation).




---

Week 6
