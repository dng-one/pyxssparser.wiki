Welcome to the pynarcissus wiki!

PyNarcissus is a standard Javascript parser created by JT Olds in Python. Here it is customized to perform some XSS taint detection. The Original Narcissus parser was written in Javascript by Brendan Eich (Javascript creator). This fork maintains the same structure and approach used in Narcissus, except adding few methods and variables to track taint propagation for any Cross Site Scripting scenario.

The below cases will be covered:

1. XSS source assigned to a global variable
             `<script>var x=document.URL; /*global variable declared*/ 
                      y=document.cookie; /*undeclared variable inside script block is global*/ 
                      function foo(){ z=document.URL /*undeclared local variable is global*/ } 
              </script>`
2. XSS source assigned to a function return value
3. XSS source passed to XSS sink function
4. XSS source assigned to XSS sink within function