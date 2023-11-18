We aim to use both Float64 and Float32 precision in CliMA's ESM. Here is a summary of some challenges / things to be aware of: 

### Float Types
- Float32 (single precision): a signed Float32 can represent a maximum value of 2^31 − 1 = 2.14748365 * 10^9
  - see [Wikipedia](http://en.wikipedia.org/wiki/Single_precision_floating-point_format) for more information
- Float64 (double precision): a signed Float64 can represent a maximum value of 2^63 - 1 = 9.22337204 * 10^18
  - see [Wikipedia](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) for more information

### A note on ClimaTimeSteppers time types
We currently use [ClimaTimeSteppers.jl](https://github.com/CliMA/ClimaTimeSteppers.jl/tree/main) for our timestepping. ClimaTimeSteppers uses Float64 for its time variables due to the increased precision. Because of this, times (start, end, and timestep) should always be Float64, whether a simulation runs with FT = Float64 or Float32. Previously, we had assumed that times were of type FT, which created problems.

### [ClimaTimeSteppers.jl](https://github.com/CliMA/ClimaTimeSteppers.jl/tree/main) and float types
- We currently use ClimaTimeSteppers (CTS) for our timestepping. CTS always stores time as a `Float64` because `Float32` does not have enough bits to accurately track time without roundoff error. `integrator.t` gets converted somewhere to Float64 during `step!`/`solve`.
- Because of this, times (start, end, and timestep) should always be Float64, whether a simulation runs with FT = Float64 or Float32. Previously, we had assumed that times were of type FT, which created problems.
- Eventually, we may track time using a data type more complicated than Float, to avoid these accuracy issues for long simulations. This may be a `DateTime` type, which would require us to specify the date that our simulation starts on (which is already required when reading in temporally-varying maps of data). However, this approach hasn't been decided on yet.

### Do's and don't's of floating point compatibility
- **DON'T retrieve FT from `eltype(t)`**
  - `t` should be a Float64 for compatibility with ClimaTimeSteppers, so we can't get FT from `t`
- **DO wrap calls to functions of time with FT**
  - since we can't infer FT from within these functions (see previous point), we need to convert the returned value to FT
  - example of function [definition](https://github.com/CliMA/ClimaLSM.jl/blob/main/docs/tutorials/Bucket/bucket_tutorial.jl#L242) and [FT-wrapped function call](https://github.com/CliMA/ClimaLSM.jl/blob/main/src/integrated/pond_soil_model.jl#L178) using good practices
- **DO wrap decimals in `FT` when [defining a new variable](https://github.com/CliMA/ClimaLSM.jl/blob/main/docs/tutorials/Canopy/soil_canopy_tutorial.jl#L249-L259)**
  - otherwise, defaults to Float64 (which may cause conflicts when we try to run simulations with FT = Float32)
  - note: the following variable definitions are equivalent: `x::FT = val`, `x = FT(val)`
  - exception: this isn't necessary when setting the value of a variable that has already been defined with type FT. In this case, the new value you're setting will get converted to type FT.
- **DO use `eps(FT)` to check that a number is small**
  - in tests or simulations, we often verify that a value (perhaps the difference of two quantities) is nearly zero. Instead of using a hardcoded number (e.g. `1e-13`) for this comparison, we should use `eps(FT)` or a multiple of it.
  - [example comparison](https://github.com/CliMA/ClimaLSM.jl/blob/main/test/standalone/Bucket/soil_bucket_tests.jl#L144-L147) using `eps(FT)`
  - see more details about `eps(FT)` below
- **DO write tests for Float32 and Float64**
  - a test should loop over both float types if it tests any of the following:
    - RHS functions
    - update aux functions
    - parameterizations
    - anything appearing in the RHS
    - types of constructed objects
    - calculations

### `eps()` in Julia
- Many real numbers can't be represented exactly with floating-point numbers. The "machine epsilon" is the distance between two representable floating point numbers, which varies for different float types.
- The differences in decimal representation across float types causes different rounding errors, which can accumulate to cause quite different values between calculations done with different float types. This is why we prefer to use the float type-specific `eps(FT)` for comparisons of near-0 values, rather than hardcoded tiny numbers.
- See the Julia docs about epsilon [here](https://docs.julialang.org/en/v1/manual/integers-and-floating-point-numbers/#Machine-epsilon)
```
julia> eps(Float64)
2.220446049250313e-16

julia> eps(Float32)
1.1920929f-7

julia> nextfloat(Float64(1))
1.0000000000000002

julia> nextfloat(Float32(1))
1.0000001f0
```

### Refs
- ClimaCoupler.jl floating point precision issues [wiki](https://github.com/CliMA/ClimaCoupler.jl/wiki/Floating-Point-Precision-Issues)
- mixed precision: https://blogs.nvidia.com/blog/2019/11/15/whats-the-difference-between-single-double-multi-and-mixed-precision-computing/