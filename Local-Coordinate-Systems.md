We chose tangent and cotangent vectors based on the normal vector to form an LCS.

## CPrimPlane
In the constructor, we define:

`m_u = normal[1] < 1.0f ? Vec3f(0, 1, 0).cross(normal) : normal.cross(Vec3f(0, 0, 1));`\
`m_v = m_u.cross(normal);`

`m_u `and `m_v `are used in texturing `getTextureCoords()` and in the calculation of the derivatives of the primitive's surface over its parametrization parameters u and v `dp()`

## CPrimDisc
In the constructor, we define one tangent vector:

`m_t = (normal.dot(Vec3f(1, 0, 0)) < 0.9f) ? normalize(normal.cross(Vec3f(1, 0, 0))) : normalize(normal.cross(Vec3f(0, 1, 0)))`

It is used in in texturing `getTextureCoords()`

## CSolidDisc
in the constructor, we define:

`const Vec3f axis1 = (normal.dot(Vec3f(1, 0, 0)) < 0.9f) ? normalize(normal.cross(Vec3f(1, 0, 0))) : normalize(normal.cross(Vec3f(0, 1, 0)));		`
`const Vec3f axis2 = normalize(normal.cross(axis1));`

They are used to calculate the points lying on the circumference
