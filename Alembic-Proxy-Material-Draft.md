(WORK/EDITING IN PROGRESS)

# Alembic Proxy Material Specification Effort

## Motivation and Goal

This document is dedicated to the specification of an "Alembic Proxy Material", i.e. to come up with a set of reserved [AbcMaterial](https://github.com/alembic/alembic/tree/master/lib/Alembic/AbcMaterial) properties, their semantics and the expected importer/exporter behavior (i.e. where to expect/attach the AbcMaterial instances in the alembic node tree).

The main goal is to cover the common workflow where alembic is used as a (static) geometry asset transfer format (in contrast to its main purpose of transferring baked animations). A commonly agreed upon material for this case allows DCC tools (Autodesk Maya, SideEffects Houdini, Esri CityEngine, ...) and preview apps (OSX Finder Preview, ...) to exchange/display nicely shaded geometry without having to rely on "glue code" to interprete/reassign the material properties.

## Open Issues/Questions
(These issues are based on the initial email discussion between Lucas Miller, Nick Porcino, Pascal Mueller, Ryan Galloway, Alex Suter and Simon Haegler)

1. Agree on an official name for this schema, currently it is "Alembic Proxy Material Schema". An alternative is "Alembic Preview Material Schema".
1. Agree on specifics of the "tags" property (see Material 0 below).
1. Should each color property be paired with a string property to hold an optional texture path?
1. Define the interplay with [AbcMaterial's existing features] (target, shader type)](https://github.com/alembic/alembic/blob/master/lib/Alembic/AbcMaterial/OMaterial.h#L96)
1. Why do we need to have 4 levels? Could we agree on one schema (swiss army knive style)?

## Definition of Alembic Proxy Material Semantics
Below content is based on the initial proposal by Nick Porcino with input from Apple and Pixar. The idea is to collect comments/complaints/whishes for each property...

Note: Materials 2/3 are based on [Burley 2012 (Disney PBS)](https://disney-animation.s3.amazonaws.com/library/s2012_pbs_disney_brdf_notes_v2.pdf)

### Material Levels

**Material 0: Lambert**

| Prop Name | Prop Type | Default Value | Description | Status |
| --------- | --------- | ------------- | ----------- | ------ |
| tags      | string array | empty | A vector of strings to be interpreted in an application specific way. For example, a tag might be "brick" which could invoke a special lambertBrick shader. | In discussion |
| baseColor | float32[3] | [0.5,0.5,0.5] | The inherent color of a surface to be used as a modulator during shading. |
| emission | float32[3] (?) | black/white (?) | A value that is to be emitted as radiance by a surface | Type? |
| opacity | float32 | 1.0 | The opacity of the surface | OK |
| ambientOcclusion | float32 | 1.0 | Ambient occlusion describes the accessibility of the surface to the surrounding radiant environment and is typically used to attenuate it. It is not intended to attenuate direct illumination sources. | confirm type |
| ambientOcclusionScale | float32 | 1.0 | The degree to which the ambient occlusion values are applied | OK |
| interfaceIndexOfRefraction | float32| 1.0 | n1 in [Schlick's equation](https://en.wikipedia.org/wiki/Schlick%27s_approximation), typically 1.0 for air |
| MaterialIndexOfRefraction
  * n2 in Schlick's equation
* Subsurface
  * The degree to which light scatters under the surface of a material

**Material 1 (base Material 0): Blinn Phong**
* SpecularExponent (ignored in M2/M3)
  * Power of the specular exponent in the case that a Blinn/Phong BSDF is in use. 
* Reflectivity (ignored in M2/M3)
  The degree to which the surrounding can be reflected

**Material 2 (base Material 0): Basic PBR**
* Specular
    Specular response to incident light
* Metallic
    A blend between a material behaving as a dielectric material at zero, and a 
    metal at one.
* Roughness
    Controls diffuse and specular response. A value of zero is smooth and shiny. 
    At one, a diffuse material will retroreflect, and the specular highlight 
    will be very spread out.
* Clearcoat
    A second specular highlight, much like the gloss that results from a clear 
    coat on an automotive finish
* ClearcoatGloss
    The glossiness of the clear coat highlight.

**Material 3 (base Material 2): Extended PBR**
* SpecularTint
    At zero, the specular highlight will use the hue, saturation, and intensity 
    of incoming light to color the specular response; at one, the material's 
    base color, and the light's intensity will be used.
* Anisotropic
    The degree to which the specular highlight is elongated in the direction of 
    the local tangent basis. A mesh that does not have a tangent basis will not 
    respond to this parameter.
* AnisotropicRotation
    The degree to which the anisotropy is rotated relative to the direction of the
    local tangent basis. Values from zero to one are mapped to zero to two PI.
* Sheen
    A specular tint that appears at glancing angles on an object
* SheenTint
    At zero, the specular highlight will use the hue, saturation, and intensity 
    of incoming light to color the specular response; at one, the material's 
    base color, and the light's intensity will be used.

### Material Geometry Modifiers
* Bump
    A value that perturbs surface normals according to the local gradient of 
    the property
* ObjectSpaceNormal
    A value that perturbs surface normals in object space
* TangentSpaceNormal
    A value that perturbs surface normals in a local tangent space
* Displacement
    Displacement of a surface relative to surface normal
* DisplacementScale
    Scaling factor for displacement

## Storage Location of Alembic Proxy Materials
todo

## Import/Export Behavior

## Importer
todo: pseudo-code for alembic importer behavior regarding the proxy material

### Exporter
todo: pseudo-code for alembic exporter behavior regarding the proxy material