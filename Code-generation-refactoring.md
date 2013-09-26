See issue `#131 <https://github.com/brian-team/brian2/issues/131>`_.

What does code generation need to do? What should the API be? What should the structure of the code be?

Aspects to consider in no particular (please edit and add to this list):

* Variables: could maybe be simplified even further if we're refactoring the rest of codegen?
* Runtime/standalone mode: at the moment a lot of the code is specific to runtime and we have to hack standalone
* Templates: happy with Jinja. Could modify the way arguments are passed to the templates to make it more fundamental to how codegen works and more flexible. There should be a way to add templates as well as using a directory of templates. Would it make sense to have templates in subdirectories as well rather than using macros? e.g. instead of a cpp_file and h_file macro in the threshold.cpp template, have a threshold/cpp and threshold/h file? Not clear that this would be an improvement actually.
* Multiple code blocks: currently implemented in devices2 branch but I'm not very happy with the design.
* i, j, k variables: at the moment these are handled via arrays, but it should be done by the templates for efficiency and standalone.
* Creating a CodeObject is currently rather complicated, going through several different functions which are hard to keep track of.
