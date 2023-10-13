The Skybox Object:

1. Is created by a factory object that has an stbi dependency and awareness of openGL. SceneObjectFactory poses a good candidate.
2. On the other hand, the skybox is not strictly a SceneObject. It has no position in the scene. In may Inherit some SceneObject methods such as rotate() but certainly not all of them. Inheritance may be out of question here.
3. It makes the most sense to destroy the Skybox object whenever the last scene that uses said skybox is destroyed. This appears to indicate shared ownership between scenes of a Skybox instance. A smart shared pointer may be the way to go.
4. Composition wise the Skybox will include a Cubemap object which in turn will include six Texture objects.
