# Alembic Proxy Material Specification Effort

## Motivation and Goal

This document is dedicated to the specification of an "Alembic Proxy Material", i.e. to come up with a set of reserved [AbcMaterial](https://github.com/alembic/alembic/tree/master/lib/Alembic/AbcMaterial) properties, their semantics and the expected importer/exporter behavior (i.e. where to expect/attach the AbcMaterial instances in the alembic node tree).

The main goal is to cover the common workflow where alembic is used as a (static) geometry asset transfer format (in contrast to its main purpose of transferring baked animations). A commonly agreed upon material for this case allows DCC tools (Autodesk Maya, SideEffects Houdini, Esri CityEngine, ...) and preview apps (OSX Finder Preview, ...) to exchange/display nicely shaded geometry without having to rely on "glue code" to interprete/reassign the material properties.

## Open Issues/Questions
(These issues are based on the initial email discussion between Lucas Miller, Nick Porcino, Pascal Mueller, Ryan Galloway, Alex Suter and Simon Haegler)

1. Agree on an official name for this schema, currently it is "Alembic Proxy Material Schema". An alternative is "Alembic Preview Material Schema".
1. Agree on specifics of the "tags" property (see Material 0 below).
1. Should each color property be paired with a string property to hold an optional texture path?
  - SH: i propose YES
  - Lucas: Are there other properties that would benefit from the optional texture path?
1. Define the interplay with [AbcMaterial's existing features (target, shader type)](https://github.com/alembic/alembic/blob/master/lib/Alembic/AbcMaterial/OMaterial.h#L96)
  - SH: i propose "ProxyMaterial" as target, "surface" as shader type. shader name should be kept open to actually link compatible shaders in the importing tool
1. Why do we need to have 4 levels? Could we agree on one schema (swiss army knive style)?
  - SH: i propose to just use "Material 3" below
  - Lucas: A problem can occur if they fill in some properties that aren't compatible with each other.  This can most likely be solved by the output side being clever.  If we went with one material, we'd want some convenience functions on the input side like isLambert.
1. How to distinguish Proxy Materials from other materials?
  - SH: simply check the material target for "ProxyMaterial"
  - Lucas: Yup, the material target is the place to do this.  "abcProxy" or "abcPreview" are also good target names

## Definition of Alembic Proxy Material
Below content is based on the initial proposal by Nick Porcino with input from Apple and Pixar. The idea is to collect comments/complaints/whishes for each property...

Note: Materials 2/3 are based on [Burley 2012 (Disney PBS)](https://disney-animation.s3.amazonaws.com/library/s2012_pbs_disney_brdf_notes_v2.pdf)

### Material Levels

**Material 0: Lambert**

| Name | Type | Default | Description | Status |
| ---- | ---- | ------- | ----------- | ------ |
| tags      | string array | empty | A vector of strings to be interpreted in an application specific way. For example, a tag might be "brick" which could invoke a special lambertBrick shader. | in discussion |
| baseColor | float32[3] | [0.5,0.5,0.5] | The inherent color of a surface to be used as a modulator during shading. | OK |
| emission | float32[3] | [0.0,0.0,0.0] | A value that is to be emitted as radiance by a surface | confirm type |
| opacity | float32 | 1.0 | The opacity of the surface | OK |
| ambientOcclusion | float32 | 1.0 | Ambient occlusion describes the accessibility of the surface to the surrounding radiant environment and is typically used to attenuate it. It is not intended to attenuate direct illumination sources. | confirm type |
| ambientOcclusionScale | float32 | 1.0 | The degree to which the ambient occlusion values are applied | OK |
| interfaceIOR | float32| 1.0 | index of refraction, n1 in [Schlick's equation](https://en.wikipedia.org/wiki/Schlick%27s_approximation), typically 1.0 for air | OK |
| materialIOR | float32 | 1.0 | index of refraction, n2 in Schlick's equation | OK |
| subsurface | float32 | 0.0 | The degree to which light scatters under the surface of a material. | OK |

Discussion
* [LM] tags could also be moved out of the actual material schema and implemented as alembic metadata/user props

**Material 1 (inherits Material 0): Blinn Phong**

| Name | Type | Default | Description | Status |
| ---- | ---- | ------- | ----------- | ------ |
| specularExponent | float32 | 1.0 | Power of the specular exponent in the case that a Blinn/Phong BSDF is in use. (ignored in M2/M3) | OK |
| reflectivity | float32 | 0.0 | The degree to which the surrounding can be reflected (ignored in M2/M3). | OK |
  
**Material 2 (inherits Material 0): Basic PBR**

| Name | Type | Default | Description | Status |
| ---- | ---- | ------- | ----------- | ------ |
| specular | float32 | 0.0 | Specular response to incident light | OK |
| metallic | float32 | 0.0 | A blend between a material behaving as a dielectric material at zero, and a metal at one. | OK |
| roughness | float32 | 0.0 | Controls diffuse and specular response. A value of zero is smooth and shiny. At one, a diffuse material will retroreflect, and the specular highlight will be very spread out. | OK |
| clearcoat | float32 | 0.0 | A second specular highlight, much like the gloss that results from a clear coat on an automotive finish | confirm type |
| clearcoatGloss | float32 | 0.0 | The glossiness of the clear coat highlight. | confirm type |

**Material 3 (base Material 2): Extended PBR**

| Name | Type | Default | Description | Status |
| ---- | ---- | ------- | ----------- | ------ |
| specularTint | float32 | 1.0 | At zero, the specular highlight will use the hue, saturation, and intensity of incoming light to color the specular response; at one, the material's base color, and the light's intensity will be used. | OK |
| anisotropic | float32 | 0.0 | The degree to which the specular highlight is elongated in the direction of the local tangent basis. A mesh that does not have a tangent basis will not respond to this parameter. | OK |
| anisotropicRotation | float32 | 0.0 | The degree to which the anisotropy is rotated relative to the direction of the local tangent basis. Values from zero to one are mapped to zero to two PI. | OK |
| sheen | float32[3] | [0.0,0.0,0.0] | A specular tint that appears at glancing angles on an object | OK |
| sheenTint | float32 | 0.0 | At zero, the specular highlight will use the hue, saturation, and intensity  of incoming light to color the specular response; at one, the material's base color, and the light's intensity will be used. | confirm description |

### Material Geometry Modifiers
(actually part of Material 0)

| Name | Type | Default | Description | Status |
| ---- | ---- | ------- | ----------- | ------ |
| bump | string | empty | Path to texture that perturbs surface normals according to the local gradient of the property | OK |
| objectSpaceNormal | string | empty | Path to texture that perturbs surface normals in object space | OK |
| tangentSpaceNormal | string | empty | Path to texture that perturbs surface normals in a local tangent space | OK |
| displacement | string | empty | Displacement of a surface relative to surface normal (displacment map). | OK |
| displacementScale | float32 | 1.0 | Scaling factor for displacement | OK |

## Storage Location of Alembic Proxy Materials

Proxy Materials shall be attached directly or via [MaterialAssignment](https://github.com/alembic/alembic/blob/master/lib/Alembic/AbcMaterial/MaterialAssignment.h). MaterialAssignment shall be used if a material instance is referenced more than once. In case of MaterialAssignments, the actual Material should be stored at the first occasion, i.e. there shall be no explicit "materials list" in the tree.

A Proxy Material shall only be attached to:
* [GeomBaseSchema](https://github.com/alembic/alembic/blob/master/lib/Alembic/AbcGeom/OGeomBase.h) instances (and descendants)
* [FaceSet](https://github.com/alembic/alembic/blob/master/lib/Alembic/AbcGeom/IFaceSet.h)

A material attached to a FaceSet shall override an already existing material on the "parent" schema instance.