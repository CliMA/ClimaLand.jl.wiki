We aim to use Float64 and Float32 precision in CliMA's ESM. Here is a summary of some challenges / things to be aware of: 

### Float Types
- Float32 (single precision): a [32-bit float](http://en.wikipedia.org/wiki/Single_precision_floating-point_format) can represent up to 7 decimal numbers (log10(2^24))
- Float64 (double precision): precision around 16 decimal numbers (log10(2^53))

### Do's and don't's of floating point compatibility
- **DON'T retrieve FT from `eltype(t)`**
  - `t` is converted to a Float64 in ClimaTimeSteppers (more details below), so we can't reliably get FT from `t`
- **DO wrap calls to functions of time with FT**
  - since we can't infer FT from within these functions, we need to convert the returned value to FT
  - example of function [definition](https://github.com/CliMA/ClimaLSM.jl/pull/353/files#diff-03528b6d5201e50d5f9fa29f34720607d2d354ae3ef062102d3005c44b406f9fR242) and [FT-wrapped function call](https://github.com/CliMA/ClimaLSM.jl/pull/353/files#diff-a3c2b314015824c9b9d9cc11d706763fe8fcd25f67a87f9ea0c9df998c9ae23fR178)
- **DO wrap decimals in `FT`**
  - otherwise, defaults to Float64 (which causes conflicts when we try to run simulations with FT = Float32)
  - important when 1. defining a new variable, and 2. passing a value to a function
  - note: the following variable definitions are equivalent: `x::FT = val`, `x = FT(val)`
  - exception: this isn't necessary when setting the value of a variable that has already been defined with type FT. In this case, the new value you're setting will get converted to type FT and stored as that.
- **DO use `eps(FT)` to check that a number is small**
  - in tests or simulations, we often verify that a value (perhaps the difference of two quantities) is nearly zero. Instead of using a hardcoded number (e.g. `1e-13`) for this comparison, we should use `eps(FT)` or a multiple of it.
  - see more details about `eps(FT)` below
- **DO define `t` as either FT or Float64**
  - in ClimaTimeSteppers, all time-related values (t_start, t_end, dt, etc) get converted to Float64, so it doesn't matter what type we define these values to be
  - it may be more clear that t is not reliably of type FT if we instead consistently define these as Float64, but I think this is a convention discussion we should have

### ClimaTimeSteppers.jl
- ClimaTimeSteppers.jl always stores time as a `Float64` because `Float32` does not have enough bits to accurately track time without roundoff error. `integrator.t` gets converted somewhere to Float64 during `step!`/`solve`.
- Eventually, we may track time using a data type more complicated than Float, to avoid these accuracy issues for long simulations. This may be a `DateTime` type, which would require us to specify the date that our simulation starts on (which is already required when reading in temporally-varying maps of data). However, this approach hasn't been decided on yet.

### `eps()` in Julia
```
julia> eps(Float64)
2.220446049250313e-16

julia> eps(Float32)
1.1920929f-7
```

### Refs
- ClimaCoupler.jl floating point precision issues [wiki](https://github.com/CliMA/ClimaCoupler.jl/wiki/Floating-Point-Precision-Issues)
- see [Julia docs](https://docs.julialang.org/en/v1/manual/integers-and-floating-point-numbers/#Machine-epsilon) for more info on this property of `eps()` 
- mixed precision: https://blogs.nvidia.com/blog/2019/11/15/whats-the-difference-between-single-double-multi-and-mixed-precision-computing/