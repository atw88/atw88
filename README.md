## Hi there 👋

<!--
**atw88/atw88** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

```c
for (int32_t y = 0; y < h; ++y) {
    for (int32_t x = 0; x < w; ++x) {
        v3_t c = (v3_t){ (float)x + 0.5f, (float)y + 0.5f, 0.0f };
        v4_t f = (v4_t){ 0.0f, 0.0f, 0.0f, 0.0f };
        v3_t p, v;
        float i, z, d = 0.0f;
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
        f.x = tanhf(f.x / 200.0f);
        f.y = tanhf(f.y / 200.0f);
        f.z = tanhf(f.z / 200.0f);    
    }
}
```
![Splash](images/splash.png)