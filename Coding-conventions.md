GENERAL

* As far as possible, prefer self-explanatory variable / function names to comments

* Configuration parameters should be stored in ASCI-format

* Law of demeter: decouple / limit interactions between modules. Cf sleeper cells in example from The Pragmatic Programmer

* 'Dead programs tell no tales' -  better to throw errors than to accept ambiguous input or output data

OPTIMIZATION

* In memory, matrices are stored column-wise so that in the matrix x = [1 2; 3 4; 5 6] the values are stored in the order 1 3 5 2 4 6. Therefore, for large matrices column-wise operations is faster than row-wise operations (e.g. mean(x, 1) is faster than mean(x, 2) for a  large square matrix).

WHITESPACE / BLANK LINE

* Code lines that exceed 76 characters should normally be truncated with '...', to continue on the next line

* 2 space indent

* 2 blank lines between functions

* Single blank line prior to 'for/while/if/else/elseif' block
  Single blank line after 'for/while/if/else/elseif' block, unless subsequent statement is only a single line (in which case no blank line is necessary)

* In the case of else/elseif statements, if at least of the indented blocks consist of more than a single line, all indented blocks should contain single blank lines before and after each if - else statement

* Single blank line prior to 'end' keyword, unless 

  - previous indentation is only one line
  - the two previous non-blank lines also contain 'end' keyword
  (in which case no blank line is necessary)

* Single blank line after 'end' keyword, unless it is the end of a function (in which case two blank lines are recommended)

* Single blank line after the following keywords, unless subsequent statement is only a single line (in which case no blank line is necessary):

- classdef
- properties
- methods
- function

* Single space between % and start of comment

* Single space before commas in function input variables (unless alignment of functions requires more spaces)

* Single space before and after equals sign (unless alignment of functions requires more spaces)
 
* Single space before and after arithmetic operators (e.g. '+', '/', '*')

* Horizontal alignment of equals sign for block of assignments to variables

* (Optional) Horizontal alignment of commas in code block of repeated calls to the same function

NAMING CONVENTIONS

* Global variables with UPPER_CASE, starting with prefix SC_ (e.g. SC_DUMMY_VARIABLE)

* Class names with PascalCase

* Variable and function names with snake_case

* When there are two or more versions of the same function (as part of development), it is better to let the function have the same name, with a number suffix, since it will otherwise be confusing why both functions exist. Example function set_angular_value is tenatitvely replaced by another function. The new function is named set_angular_value_1 (or set_angular_value_2)

* n denotes length of an array, list etc

* Hungarian notation should not be overused, but when deemed necessary:

  - str_     char variables          (e.g. str_filename)
  - h_       handle variables        (e.g. h_axes, h_plot, h_my_class_object)
  - fcn_     function variables      (e.g. fcn_my_function)
  - b_       logical (binary) arrays (e.g. b_y_above_zero)
  - ind_     numerical indexing      (e.g. ind_y_above_zero)
  - btn_dwn_ button down callback functions (e.g. btn_dwn_figure_press)
  - m_       member variables with set / get functions:
             
              function set.x(obj, val)
                obj.m_x = val;
              end
   
  - enc_    cell variables ('encapsulated'), e.g. enc_my_cell_variable
  
* Temporary variables:

  - ind, indx for numerical (non-logical) indexing of arrays
  - pos       for logical indexing
  - count     for keeping track of position in arrays and while loops
  - ret, val  for return variables when no more descriptive name is necessary
  - tmp_x     for temporary subset of x in loop:
      
      for i=1:length(x)
        tmp_x = x(i); 
        (...), 
      end
      
  - i as incrementing variable in loop, j, k , ... for inner loops, OR i_x for looping through variable x:
  
      for i=1:length(x)
        for j=1:length(y)
        (...)
        end
      end
      
      for i_x=1:length(x)
        for i_y=1:length(y)
        (...) 
        end
      end
      
FUNCTIONS

* Terminate functions with end keyword

* Separately defined functions are prefered to nested functions (to facilitate testing)

CLASSES

* Order of declarations and implementations in class file:
  
  - Abstract properties
  - Abstract methods
  
  - Empty function declarations
  
  - Properties + Dependent properties
  
  - Constructor
  
  - Methods
  
  - get / set methods
  
  - static metods
  
* Order in each subgroup above:
    1. Abstract
    2. Public
    3. Protected
    4. Private