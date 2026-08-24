Hi folks, the next Vulkan Docs call is on Monday, 24 August @ 9am PDT. 

Some topics below - LMK if there are others to discuss. Thx,

Marty

**Join Zoom Meeting**  
https://khronosgroup.zoom.us/my/khrdevrel  
**Password: 134679** 
**Meeting ID: 279 636 9096**  
One tap mobile  
+12532158782,,2796369096#,,#,134679# US  
+13017158592,,2796369096#,,#,134679# US  

Dial by your location  
        +1 253 215 8782 US  
        +1 301 715 8592 US  
        +1 312 626 6799 US (Chicago)  
        +1 346 248 7799 US (Houston)  
        +1 669 900 6833 US (San Jose)1434  
        +1 929 205 6099 US (New York)  
        877 853 5247 US Toll-free  
        888 788 0099 US Toll-free  
Meeting ID: 279 636 9096  
Password: 134679  
Find your local number: https://khronosgroup.zoom.us/u/ackuLSad9a

Agenda: docs.vulkan.org call - 24 August 2026 (09:00 - 10:00 PDT / 17:00 - 18:00 BST)

* Next call?  US Holiday - cancel?
* Update on Deque meeting/actions
* Update on Analytics
* Review/Discuss DevRel Update  Slides (if needed)
* Review priority items from below (Items in Bold are new):
  * Antora-ui_khronos
    * Defer - 35 - Improve dark mode color palette
  * Vulkan-Site PRs
    * 219 - Fix multilang script javascript.
    * 170 - Improved contrast for copy-toast in dark mode
  * Defer:
    * 162 - Draft: Add a minimal test playbook / site170 - Improved contrast for copy-toast in dark mode
    * 157 - dark mode css changes. (Fixes #156. Related to Antora PR 35?)
    * 131 - Update antora
    * 114 - Update dependencies in docs-site package.json and lock file
  * Vulkan-Site Issues
    * #211 - Add site-specific test cases for search
    * #208 - Fix pull_request_target CI cancellation => misleading CI failure
    * Defer - #201 - Incremental improvement to static nav extension
    * #197 - Add link checker after site build
    * #178 - Move to inline SVG image support
    * #174 - Typology of search for "SPIR-V"
    * #168 - spirv.js triggering noisy warnings from eslint (transferred)
    * #167 - Link (and some nav image) contrast too low in dark mode, per ANDI (transferred)
    * #166 - [BUG] aria-label attributes removed from UI in recent PRs
    * #164 - [BUG] Mobile header layout bug
    * #160 - [BUG] Table overlaps with Contents column on the right and resizing left column moves the center text
    * #159 - [BUG] Search results of sources are not visible with search results with a lot of entries.
    * Defer - #158 - Minimal feature-complete site component (PR 157)
    * Defer - #156 - [BUG] Text is invisible for example blocks in dark mode
    * #155 - Add popup for table / API anchors
    * #150 - [BUG] Anchor links not jumping to actual caption
    * Defer
      * #143 - Documentation Dark Mode Contrast is too high (PR 147)
      * #137 - Math not rendering properly when split across multiple source lines
      * #128 - Use Antora Navigator to reduce TOC size, particularly for refpages module
      * #126 - Setting repository branch when pulling Vulkan-Docs
      * #122 - Merge antora-ui-khronos repo into Vulkan-Site (PR 153)
      * #111 - [FEATURE] add slang highlighting support
      * #97 - [BUG] Need the ability to search for word sequences
      * #95 - [FEATURE] Add Arabic Language Support to Vulkan Documentation
      * #74 - Add component for meta-information
      * #62 - Documentation Project Content Meta-Tracker
      * #57 - Incorporate updated antora-lunr search once merged there
      * #55 - Going through all instances of X
      * #52 - Prioritize refpages/function documentation in search results
      * #51 - Present search results as a separate page, not a popup?
      * #39 - Some Latex math not being rendered
      * #37 - add section numbers in the spec (at least as optional?)
      * #28 - Evaluate cross module linkage
      * #22 - Make Valid Usage blocks collapsible
      * #16 - Resizable and Collapsible left navigation pane
      * #9 - Ability to browse different versions of the spec
      * #6 - Categories in the left column
      * #4 - [New Docs] New Site has no Prev/Next buttons
  * Vulkan-Samples Issues/PRs related to docs
    * None ATM
  * Vulkan-Tutorial GilLab
    * None ATM
  * Vulkan-Tutorial PRs
    * 464 - Explain why <map> is needed before the multimap example
    * 463 - Mention Wayland surface creation alongside X11
    * 462 - Add direct-to-display (VK_KHR_display) support to Simple Engine (#252)
    * 461 - Implement reference counting in ResourceManager (#320)
    * 460 - Fix incorrect memoryBarrier-then-barrier ordering in the compute memory consistency chapter (#438)
    * 459 - Fix vk::raii::CreateImageView typo in the Image views chapter
    * 456 - Remove the last vestages of renderpasses or framebuffer instruction
    * 455 - 22_descriptor_layout.cpp draw call crashes
    * 454 - Address #122 by stopping mixing of C++ with C
    * 443 - Fix segfault on window close: let GLFW outlive the Vulkan objects
    * 442 - Add missing synchronization2 feature check and enable flag
    * 440 - Fix depth-stencil image aspect masks
    * 427 - Remove unused helper function
    * 271 - Update 01_Image_view_and_sampler.adoc
    * Defer
      * 212 - Use designated initializers and use explicit array types
      * 202 - Add C language examples alongside C++ in Vulkan tutorials
      * 106 - add explainer text for identified problem spots
      * 38 - update xcode environment schema
  * Vulkan-Tutorial Issues (Steve to walk through triage list)
    * #457 - Should isDeviceSuitable() also check presentation support in the Window Surface chapter?
    * #452 - Difficulty reading code in the tutorial
    * #451 - "Multithreading with Vulkan" chapter is missing part of source code
    * #444 - Drawing a triangle / Drawing / Rendering and presentation has a sub-chapter that still uses render passes
    * #439 - Possible validation error in https://docs.vulkan.org/tutorial/latest/07_Depth_buffering.html
    * #438 - Advanced Vulkan Compute Memory Models issue
    * #436 - Validtion error in lesson 03.03.01 Command buffers
    * #435 - Base code page needs additional clarification for wayland users
    * #403 - discrepancy between documentation and example implementation in Building a Simple Engine
    * #399  - Unmentioned changes to the code in the mipmaps chapter
    * #379 - [FEATURE] Difficult to understand C++ RAII syntax in tutorial (PR 202)
    * #378 - Tracking issue for tutorial code/documentation parity
    * #377 - The glTF model appears to be mirrored on-screen in tutorial 35
    * #375 - Inconsistency in chapter "Rendering Mutliple Objects" with previous chapters and crash on close
    * #373 - Attampt to index refCounts with std::string when std::type_index is expected
    * #370 - Assignment to perspectiveMatrix breaks const-correctness
    * #365 - Confusing Jumps in code style between nested for loops and nested lambda functions
    * #362 - Is the RenderGraph example code reversing execution order?
    * #356 - Add Section For Buffer Device Address and Vertex Pulling
    * #354 - 22_descriptor_layout fails with VVL error and crash (PR 357 - can we close?)
    * #341 - MSAA page documentation is inconsistent with the code: it is outdated.(duplicate of #247)
    * #326 - Confusion in Chapter "Swapchain recreation"
    * #320 - ResourceManager doesn't implement Reference Counting.
    * #317 - Step 4 - Image views and Dynamic Rendering
    * #316 - Wrong fields specified in image layout transition in Chapter06 Texture Mapping.
    * #311 - why do we always fetch in findktx.cmake
    * #310 - renderFinishedSemaphores incorrectly allocated per swapchain image instead of per frame in flight
    * #306 - Confusion at Chapters "Physical devices and queue families" and "Logical device and queues"
    * #305 - Unreadable formatting of lambdas
    * #304 - Device Extensions Feedback
    * #303 - Update C++ module guidance in line with upstream changes
    * #302 - Frames in Flight Feedback
    * #300 - Skip recommendation of Vulkan-Hpp module (PR 301)
    * #299 - Should the C++20 module be recommended to beginners? (PR 301)
    * #292 - Missing some basic tutorial concepts
    * #282 - Resizing the window gives an error (PR 297)
    * #274 - Multisampling chapter still uses render passes
    * #268 - Validation layer complains missing vk::KHRShaderDrawParametersExtensionName
    * #261 - Calculation of swapchain image count is confusing
    * #256 - Lesson 3 Validation Layers Feedback
    * #252 - direct to display mode
    * #251 - Swap chain creation mentions an imageCount variable but doesn't use it
    * #247 - Rendering and presentation chapter still refers to render passes
    * #245 - Compute shader chapter documentation not properly updated to timeline semaphores
    * #224 - Clean up depth format selection code
    * #220 - Incorrect checking for eErrorOutOfDateKHR
    * #192 - Why are there two copies of vcpkg.json?
    * #179 - Vulkan Tutorial code snippet doesn't match explanation
    * #172 - Lab task level in ray tracing chapters does not work
    * #170 - Add chapter on profiling using Tracy
    * #159 - Outdated KTX info
    * #151 - Unnecessary explicit flip of projection matrix
    * Defer
      * #144 - Lesson 10, grab a pen
      * #143 - MacOS support
      * #141 - information missmatch/missing after adding modules and raii
      * #138 - Segmentation fault on program termination with RAII Vulkan headers
      * #135 - Make staging optional
      * #130 - Compute chapter still uses fences
      * #127 - Import Vulkan-hpp macros are not explained
      * #126 - Code indentation and line breaks are all over the place
      * #125 - Inconsistent vector type declaration
      * #124 - Odd formatting for while loops
      * #122 - Don't mix up Vulkan C header and CPP header syntax
      * #121 - Rendering and presentation chapter is partly confusing
      * #115 - Scalar layouts for uniform buffers
      * #112 - Lesson 9, I like to whine
      * #111 - Add exception handling for vk::SystemError
      * #110 - Lesson 7 nitpicks
      * #109 - Lesson 6 text and code mismatch
      * #108 - Lesson 5 text & code mismatch
      * #107 - More Wayland methods?
      * #105 - Code snippet that isn't explained in "Logical devices and queues"
      * #102 - Small validation warning about DrawParameters
      * #94 - the updated tutorial page is a bit mixed up.
      * #65 - Semaphore setup may need rework (close?)
      * #64 - Validation Layers - vagueness around VK_ERROR_LAYER_NOT_PRESENT
      * #62 - Shader modules rephrase
      * #57 - Add emphasis on the difference between imageIndex and currentFrame (close?)
      * #55 - 02 Combined Image Sampler does not explicitly state fragment shader changes
      * #49 - Check and update according to best practices
      * #46 - Unused helper function
      * #34 - Possibly wrong code snippet
      * #31 - Rework descriptor setup
      * #25 - Check copyright header requirements
      * #21 - Adopt spec links to new documentation site structure
      * #16 - Rework the FAQ
      * #12 - Rework the device selection part of the tutorial
      * #6 - Add new intro paragraphs
      * #3 - Make swapchain resizing “smoother”
      * #1 - Add Chapter “Where to go from here?”
  * Vulkan-Guide PRs
    * 347 - add AI tools and Vulkan development guide to documentation (Defer)
  * Vulkan-Guide Issues
    * #343 - Naming convention for semaphores
    * #185 - Unclear when non-core formats are allowed to be used
    * Older issues?  #5 - #15
* Opens
