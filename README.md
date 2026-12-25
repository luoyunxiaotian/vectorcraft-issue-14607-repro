# vectorcraft-issue-14607-repro

Sample reproduction files for [storytold/vectorcraft#14607](https://github.com/storytold/vectorcraft/issues/14607).

## Files

- `未来·幼儿楼梯墙_方案B深化.vectorcraft` (~29.3 MB)
- `未来·幼儿楼梯墙_方案B深化.ai` (~41.9 MB)

## How to Reproduce

1. Create a new `.ai` document in Adobe Illustrator 2021 (`25.4.1`, 64-bit).
2. Open either `未来·幼儿楼梯墙_方案B深化.vectorcraft` (in VectorCraft `0.26.0` / `0.27.0`) or `未来·幼儿楼梯墙_方案B深化.ai` (in Illustrator).
3. Copy a vector shape with a **Drop Shadow** (`Appearance → Add New Effect → Stylize → Drop Shadow`) and paste/drag it into the new `.ai` document.
4. Illustrator reports an unknown error (*"无法完成操作，因为出现未知错误。"* / *"The operation cannot complete because of an unknown error."*), and after clicking OK only the shadow is transferred without the vector shape itself.
