# Matrix Calculation

Check out how you can do the matrix calculation below.

## Create Matrices
```c++
Matrix3d matrix1(2.0f, 3.0f, 1.0f, 
                 2.0f, 1.0f, 4.0f, 
                 5.0f, 3.0f, 2.0f);

Matrix3d matrix2(5.0f, 3.0f, 2.0f, 
                 2.0f, 1.0f, 1.0f, 
                 5.0f, 3.0f, 2.0f);
```

## Output a Matrix
```c++
matrix1.show();
```

## Matrices Addition
```c++
Matrix3d result = matrix1 + matrix2;
// or 
matrix1 += matrix2;
```

## Matrices Subtraction
```c++
Matrix3d result = matrix1 - matrix2;
// or 
matrix1 -= matrix2;
```

## Scalar Multiplication
```c++
Matrix3d result = matrix1 * 3;
// or 
matrix1 *= 3;
```

## Scalar Division
```c++
Matrix3d result = matrix1 / 3;
// or 
matrix1 /= 3;
```

## Matrices Multiplication
```c++
Matrix3d result = matrix1 * matrix2;
// or
matrix1 *= matrix2;
```

## Identity Matrix

- This will reset the matrix into an identity Matrix

```c++
Matrix3d identityMat = matrix1setMatrixAsIdentityMatrix();

```

- Output
```
[1, 0, 0,
 0, 1, 0,
 0, 0, 1]
```

## Inverse Matrix
```c++
Matrix3d inverseMat = matrix1.getInverseOfMatrix();
```

## Transpose
```c++
Matrix3d transposeMat = matrix1.getTransposeOfMatrix();
```

## Vector Transformation

- Note: Do not use ```.show()``` for outputting vector, that function only works for matrices only. (Use ```cout``` instead)
```c++
Matrix3d matrix1(0.0f, 0.0f, 0.0f, 
                 0.0f, 0.0f, -1.0f, 
                 0.0f, 1.0f, 0.0f);

Vector3d vector(0,1,0);

Vector3d resultVec = matrix1 * vector;
```