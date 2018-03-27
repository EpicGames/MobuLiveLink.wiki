# Accessing the data in Unreal

Note: In 4.18 the LiveLink window will look slightly different and not list the Subjects in the source however adding / removing sources works identically

For accessing the LiveLink data inside of Unreal you have three options:

### Using an Animation Blueprint

If the object you are streaming has a skeleton in Unreal then you can use an Animation Blueprint and the new LiveLink Pose node to easily access this data. A video showing how to do this using Unreal's basic Skeletal Cube can be found here: [https://epicgames.box.com/s/ogm3xt7tiaqjxhp2uideux83q0pszpwn](https://epicgames.box.com/s/ogm3xt7tiaqjxhp2uideux83q0pszpwn)

### Using a Component

If your object does not have a Skeleton such as a Camera you can use a Component on your Actor to get the Subject Data. I have created a very basic example which lets you access the Transforms and Parameters of a subject in a plugin which you can download for 4.18 and 4.19 below.

A much more fully featured plugin is in development which will support access of Metadata and Timecode, lets you drive actors and meshes in editor and preserves the hierarchy of the transforms. This should be released relatively soon.

A video showing the usage of the plugin for accessing a Camera's data can be found here: [https://epicgames.box.com/s/n2euivv1ewsrz55rirv2edu8uwdrszyk](https://epicgames.box.com/s/n2euivv1ewsrz55rirv2edu8uwdrszyk)

If you are comfortable in C++ this is easy to extend this should you require more information about the Subject such as Bone Parents or Timecode.

The 4.18 LiveLink component plugin can be downloaded here: [https://epicgames.box.com/s/53utbngikmlp7o2dqjmeqj7c9mhfqtq7](https://epicgames.box.com/s/53utbngikmlp7o2dqjmeqj7c9mhfqtq7)

The 4.19 LiveLink component plugin can be downloaded here: [https://epicgames.box.com/s/19ud063avdr1uyj44k0m7lcl2a2mkgkl](https://epicgames.box.com/s/19ud063avdr1uyj44k0m7lcl2a2mkgkl)

### Using a MotionController Component (4.19 and above only)

MotionController Components have been updated to accept LiveLink data as a source which should replace the LiveLink component. I am still investigating the exact set up of this and will put documentation here when I have. If you have 4.19 preview available please feel free to experiment with in the meantime.




