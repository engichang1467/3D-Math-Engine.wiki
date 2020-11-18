# Quaternion Calculation

Check out how to calculate Quaternion

## Create Quaternion
```c++
Vector3d axis(1,0,0);
Quaternion3d q(90.0f, axis);
```

## Output Quaternion
```c++
q.show();
```

## Quaternion Addition
```c++
Quaternion3d q(90.0f, axis);
Quaternion3d p(10.0f, axis);

Quaternion3d result = q + p;
// or
q += p
```

## Quaternion Subtraction
```c++
Quaternion3d result = q - p;
// or
q -= p;
```

## Quaternion Multiplication
```c++
Quaternion3d result = q * p;
// or
q *= p;
```

## Quaternion (Scalar) Multiplication
```c++
Quaternion3d result = q * 3.0f;
// or
q *= 3.0f;
```

## Quaternion Norm
```c++
float magnitude = q.norm();
```

## Quaternion Unit Norm
```c++
q.normalize();
// Special form
q.convertToUnitNormQuaternion();
```

## Quaternion Conjugate
```c++
q.conjugate();
```

## Quaternion Inverse
```c++
q.inverse();
```