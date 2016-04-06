(WORK/EDITING IN PROGRESS)

# Alembic Proxy Material Standardization Effort

This page is dedicated to the design of an Alembic Proxy Material definition, i.e. to come up with a set of reserved AbcMaterial properties, their semantics and the corresponding importer/exporter implementation guidelines (i.e. where to expect/attach the AbcMaterial instances in the node hierarchy).

## Preamble

### Goal
Find an agreement between vendors on a common set of basic material properties with semantics and storage locations to enable preview and transportation of alembic materials between DCC apps.

### Open Issues/Questions
(These issues are based on the initial email discussion between Lucas Miller, Nick Porcino, Pascal Mueller, Ryan Galloway, Alex Suter and Simon Haegler)

1. Agree on official name for this schema, currently it is "Alembic Proxy Material Schema". An alternative is "Alembic Preview Material Schema".
1. Agree on specifics of the "tags" property (see Material 0 below).
1. Should each color property be paired with a string property to hold an optional texture path?
1. Interplay with AbcMaterial's [existing features (target, shader type)](https://github.com/alembic/alembic/blob/master/lib/Alembic/AbcMaterial/OMaterial.h#L96)

## Definition of Alembic Proxy Material Semantics
Below content is based on the initial proposal by Nick Porcino with input from Apple and Pixar. The idea is to collect comments/complaints/whishes for each property...

### Material Levels

**Material 0: Lambert**

* Tags
  * Type: string array
  * A vector of strings to be interpreted in an application specific way. For example, a tag might be "brick" which could invoke a special lambertBrick shader.

* BaseColor
  * Type: float32[3]
  * Default: 0.5,0.5,0.5
  * The inherent color of a surface to be used as a modulator during shading.
 
 Property: Emission
    A value that is to be emitted as radiance by a surface
 
 Property: Opacity
    The opacity of the surface

 Property: AmbientOcclusion
    Ambient occlusion describes the accessibility of the surface to the 
    surrounding radiant environment and is typically used to attenuate it. It is 
    not intended to attenuate direct illumination sources.
 
 Property: AmbientOcclusionScale
    The degree to which the ambient occlusion values are applied

 Property: InterfaceIndexOfRefraction
    n1 in Schlick's equation, typically 1.0 for air
 
 Property: MaterialIndexOfRefraction
    n2 in Schlick's equation

 Property: Subsurface,
    The degree to which light scatters under the surface of a material
 
 
**Material 1 (base Material 0): Blinn Phong**

 Property: SpecularExponent (ignored in M2/M3)
    Power of the specular exponent in the case that a Blinn/Phong BSDF is in use.
 
Property: Reflectivity (ignored in M2/M3)
  The degree to which the surrounding can be reflected


**Material 2 (base Material 0): Basic PBR**

 Property: Specular
    Specular response to incident light
 
 Property: Metallic
    A blend between a material behaving as a dielectric material at zero, and a 
    metal at one.

 Property: Roughness
    Controls diffuse and specular response. A value of zero is smooth and shiny. 
    At one, a diffuse material will retroreflect, and the specular highlight 
    will be very spread out.
 
 Property: Clearcoat
    A second specular highlight, much like the gloss that results from a clear 
    coat on an automotive finish
 
 Property: ClearcoatGloss
    The glossiness of the clear coat highlight.



**Material 3 (base Material 2): Extended PBR**

 Property: SpecularTint
    At zero, the specular highlight will use the hue, saturation, and intensity 
    of incoming light to color the specular response; at one, the material's 
    base color, and the light's intensity will be used.
 
 Property: Anisotropic
    The degree to which the specular highlight is elongated in the direction of 
    the local tangent basis. A mesh that does not have a tangent basis will not 
    respond to this parameter.
 
 Property: AnisotropicRotation
    The degree to which the anisotropy is rotated relative to the direction of the
    local tangent basis. Values from zero to one are mapped to zero to two PI.
 
 Property: Sheen
    A specular tint that appears at glancing angles on an object
 
 Property: SheenTint
    At zero, the specular highlight will use the hue, saturation, and intensity 
    of incoming light to color the specular response; at one, the material's 
    base color, and the light's intensity will be used.
 


### Material Geometry Modifiers

 Property: Bump
    A value that perturbs surface normals according to the local gradient of 
    the property
 
 Property: ObjectSpaceNormal
    A value that perturbs surface normals in object space
 
 Property: TangentSpaceNormal
    A value that perturbs surface normals in a local tangent space

 Property: Displacement
    Displacement of a surface relative to surface normal
 
 Property: DisplacementScale
    Scaling factor for displacement

## Storage Location of Alembic Proxy Materials