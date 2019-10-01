
## Classic shade
- [Introductoin](rhttps://unity3d.com/fr/learn/tutorials/topics/graphics/gentle-introduction-shaders)
- [Tutorial SL](https://docs.unity3d.com/2017.4/Documentation/Manual/SL-DataTypesAndPrecision.html)
## CG/ HLSL
- https://docs.unity3d.com/2017.4/Documentation/Manual/SL-ShaderPerformance.html
- https://docs.unity3d.com/2017.4/Documentation/Manual/SL-Reference.html

## Type SL
float, half, fixed, int; float3 , half4 ,float4x4 ;sampler2D ,samplerCUBE 
## Regular Shader
- [Introduction](https://docs.unity3d.com/Manual/class-Shader.html)

# Compute Shader
- [Info >](https://docs.unity3d.com/Manual/class-ComputeShader.html)
- Blog
  - https://medium.com/@simonalbou/lusage-de-compute-shaders-sur-unity-un-gain-de-performance-violent-54c1b0f72698

## Write
``` HLSL

#pragma kernel FillWithRed

RWTexture2D<float4> res;

[numthreads(1,1,1)]
void FillWithRed (uint3 dtid : SV_DispatchThreadID)
{
    res[dtid.xy] = float4(1,0,0,1);
}
```
## Invoke
"Invoking compute shaders: In your script, define a variable of ComputeShader type and assign a reference to the Asset. This allows you to invoke them with ComputeShader.Dispatch function. See Unity documentation on ComputeShader class for more details."
- [ComputeShader.Dispatch()](https://docs.unity3d.com/ScriptReference/ComputeShader.Dispatch.html)
  - Linked:  FindKernel, GetKernelThreadGroupSizes, DispatchIndirect, Compute Shaders.
- SetBuffer, SetFloat, SetFloats, SetInt, SetInts, SetTexture...
- [ComputeBuffer](https://docs.unity3d.com/ScriptReference/ComputeBuffer.html)
  - ComputeBufferType : StructuredBuffer<T> and RWStructuredBuffer<T>
