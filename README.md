![Splash](images/splash.png)
```c
for (int32_t y = 0; y < h; ++y) {
    for (int32_t x = 0; x < w; ++x) {
        v3_t c = (v3_t){ (float)x + 0.5f, (float)y + 0.5f, 0.0f };
        v4_t f = (v4_t){ 0.0f, 0.0f, 0.0f, 0.0f };
        v3_t p, v;
        float i = 0.0f, z = 0.0f, d = 0.0f;
        while (++i <= 75.0f) {
            const float ti = t + i;
            v = v3normal(v3cos((v3_t){ ti / 2.0f + 4.2f, ti / 2.0f + 4.0f, ti / 2.0f + 0.0f }));
            p = v3fmul(v3normal((v3_t){ 2.0f * c.x - s.x, 2.0f * c.y - s.y, 2.0f * c.z - s.y }), z);
            p.z += 10.0f;
            p = v3add(v3fmul(v, v3dot(v, p)), v3cross(v, p));
            d = 0.2f * sqrtf((p.x / 1.5f) * (p.x / 1.5f) + (p.y / 8.5f) * (p.y / 8.5f));
            z += d;
            f.x += 2.0f / d / z;
            f.y += z / d / z;
            f.z += 25.0f / d / z;
            f.w += 1.0f / d / z;
        }
        f = v4tanhf(v4fmul(f, 1.0f / 200.0f));
    }
}
```
