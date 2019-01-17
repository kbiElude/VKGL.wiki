# Introduction

OpenGL support under Windows is inconveniently split between a number of dynamically-link libraries. These are:

- GDI32 (Pixel format queries & setters + buffer swap entrypoint)
- OpenGL32 (OpenGL 1.1 + WGL entrypoints)

Since it's not just a single DLL file, this raises a number of issues:

**VKGL logic needs to be split between two entities. WSI state living in GDI32 needs to be accessible to the other side,  and the other way around.**

Any OpenGL app to be actually functional must load into (and maintain) both DLLs in the process space so there's no need to IPC all the data around. This still introduces complexity to the way things need to be laid out at code level.

**If we create our own versions of the DLLs, we need to expose all entrypoints exported by these libraries, not just the ones we care about or support.**

OpenGL32 DLL is not a big deal since GL 1.1 entrypoints are set in stone but GDI32 DLL is a platform library subject to change at any time. Sure, many entrypoints are documented in MSDN and unlikely to be ripped out due to the requirement of maintaining backward compatibility with all the legacy apps out there, but platform owner may add any entrypoints at their convenience at any time. If we do not export these entrypoints, we risk breaking the platform's neck, should anyone (woe betide!) decide to replace their system binary with VKGL's or do anything that would effectively result in an analogous effect.

# What do?

Since VKGL is effectively a proof-of-concept project, I decided to take a different path. Instead of burning time on writing a script that would extract a list of entrypoints exported by GDI32 system library found on the running platform, dynamically load original system libraries and reroute calls from VKGL's flavor of GDI32, I instead decided to give Detours a shot. If you haven't had a chance to use it, it's a nifty project which lets you override func pointers, initialized by OS for the running process when a DLL is loaded into process, with your own entrypoints. It also provides you func ptrs to the original entrypoints. Both allow you to hijack calls to any entrypoint of your interest, and leave the rest intact. Perfect for what we need.

Your new entrypoints can be implemented in a single DLL. This is perfect since it saves us all the extra code which would be needed, had the states been split between two (or more) DLLs.

The only problem is: no OpenGL app will want to load VKGL's DLL on its own. Instead, we need to explicitly tell it to do so. Best if it happens at app's launch time, since we must not make any assumptions regarding how the application actually links with GDI32 and OpenGL libraries. It could be statically linked with these, but it could also do manual func ptr fetching at some point in app's life time. Whoops.

Detours solves this in a number of ways. For VKGL, it seemed the most appropriate to use a separate Launcher project which loads a specified binary into its process space, rewires the function pointers and then actually runs the binary.

# OK OK, so how do I use VKGL to run stuff?

If you look at Launcher project's only CPP file, you'll notice there are two text strings defined there:

* One which points to the location where VKGL.dll can be found
* The other which tells which executable you want the launcher to run.

Update these accordingly. Build VKGL (this will take a minute or two). Run Launcher. That's it.

Make sure to check other wiki pages here to get the latest status on what VKGL can actually handle. OpenGL is *huge*. The amount of time I can devote to this project, at least at the time of writing, is limited. Compromises need to be made. Please be understanding.

# That's terrible!

Yup, but that's the best I could come up with for now without spending too much time doing research in the area I'm not exactly super-excited about. If you have a better idea on how to solve this problem without a time-consuming refactoring of existing codebase, I'll be happy to hear about it! Please shoot me an email or open an issue here in GitHub.