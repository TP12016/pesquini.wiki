
***
# **Style Sheet - Pesquini**
***
## Table of Contents

[1. Introduction](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#1-introduction)  
[2. Inspiration of Standards](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#2-inspiration-of-standards)  
[3. Source Code Layout](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#source-code-layout)  
[4. Class](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#4-class)    
  >[4.1. Class name](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#41-class-name)  
  >[4.2. Spaces](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#42-spaces)  

[5. Method](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#5-method)  
  >[5.1. Method name](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#51-method-name)  
  >[5.2. Method argument](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#52-method-argument)  

[6. Variables Name](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#6-variable-name)  
[7. Comments](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#7-comments)  
  >[7.1. One line comment](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#71-one-line-comment)  
  >[7.2. Multi-line comment](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#72-multi-line-comment)  

[8. Blocks](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#8-blocks)
  >[8.1.One line Block](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#81-one-line-block)  
  >[8.2. Multiple lines Block](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#82-multiple-lines-block)      
   
[9. Constant](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#9-constant)  
[10. Hashes](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#10-hashes)  
[11. Symbols](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#11-symbols)  
[12. Control Follow](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#12-control-flow)  
[13. Routes](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#13-routes)    
[14. Header](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#14-header)       
[15. CSS Style](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#15-css-style)

[16. Operators](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#16-operators)

[17. Exception](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#17-exception)

[18. Logging](https://github.com/TP12016/pesquini/wiki/Style-Sheet/#18-logging)

## 1. Introduction
  <align="justify"> In a software project, independent of your size, it's important be build very well. The building is split in some stages, style sheet(focus of this document), good programming practices like, good names for variables and methods, atomic operations, etc.         
  <align="justify"> This document brings the style sheet standard, that will be followed on **Pesquini**. When developers use the same pattern,the reading and visibility of the source code is more organized, improving the experience of developers.

## 2. Inspiration of Standards
  <align="justify"> Our choices for style sheet were based on several sources. The sources are: The stylish utilized by Ruby community, the book [Rails Tutorial](https://www.railstutorial.org/book), written by Michael Hartl, the book [Ruby Metaprogramming](https://pragprog.com/book/ppmetr2/metaprogramming-ruby-2), written by Paolo Perrota, the book [The Rails 4 Way](http://www.amazon.com/Rails-Edition-Addison-Wesley-Professional-Ruby/dp/0321944275/ref=dp_ob_title_bk).

## 3. Source Code Layout
* Use soft-tabs with a two space indent.
* Keep lines fewer than 80 characters.
* Never leave trailing whitespace.
* Use `UTF-8` as the source file encoding.
* Use two **spaces** per indentation level (aka soft tabs). No hard tabs.
* Use one space before and after operators.     
* Use one space after commas.     

  ```Ruby
  # bad - four spaces
  def some_method
      do_something
  end

  # good
  def some_method
    do_something
  end
  ```        
* Don't use `;` to separate statements and expressions. As a
  corollary - use one expression per line.

  ```Ruby
  # bad
  puts 'foobar'; # superfluous semicolon

  puts 'foo'; puts 'bar' # two expressions on the same line

  # good
  puts 'foobar'

  puts 'foo'
  puts 'bar'

  puts 'foo', 'bar' # this applies to puts in particular
  ```

* Prefer a single-line format for class definitions with no body.

  ```Ruby
  # bad
  class FooError < StandardError
  end

  # okish
  class FooError < StandardError; end

  # good
  FooError = Class.new(StandardError)
  ```

## 4. Class

### 4.1. Class name

* The name of a class should start with an upper case letter.

    ```Ruby        
    class State
    ```

* And has to use CamelCase standard.

    ```Ruby    
    class SanctionType
    ```

* The class should have significant name, that suits its purpose.
* And also put the description of the class in the file head.

### 4.2. Class Struct

* Should always have a line break after class declaration,and one before the end of the class(last end).
    ```Ruby
    class UsersController < ApplicationController
    
    end

    ```
* Should always have a space before and after the inheritance class.

    ```Ruby
    class UsersController < ApplicationController
    ```

## 5. Method

* Comments about the method should use the API standard.
* With the description of the method, parameters and return.

    ```Ruby
    # 
    # Method that manipulates the payments to the enterprise.
    # @param enterprise [String] keeps enterprises information.
    # 
    # @return [String] position of most payment enterprises.
    def enterprise_payment_position( enterprise )
    ```

### 5.1. Method name

* Method's name should start with lower case letter.
* Also use a significant name, to describe its purpose.
* If it has more than one word, split them with `_`.

    ```Ruby
    def last_sanction, def payment_after_sanction?
    ```

* All methods should be followed by parentheses, unless it's a kernel method.
* Even if it doesn't has an argument.

    ```Ruby
    def last_sanction(), def payment_after_sanction?()
    ```

### 5.2. Method argument

* Method argument should have space in between the parentheses.
* If the function don't receive parameters, the parentheses will not be used.  
* And none space between the method name and the parentheses of the argument.

    ```Ruby
    def self.enterprise_position( enterprise )
    ```

## 6. Variable Name

* Variable name should start with lower case letter.
* And if it's more than one word, split them with `_`.
* Use significant names in variables.
* Always initialize the variables.

    ```Ruby
    @current_user = user, @user = User.new
    ```

* Always comment the variable purpose and put inbetween `[]` its type, in the beginnig of the comment.
* Comments about the variable shoud stay in the line above, not in the same line.

    ```Ruby
    # [String] receives enterprises payments.
    payment_position = Enterprise.featured_payments
    ```
          
## 7. Comments
### 7.1. One line comment

* The comments should be written in english.
* Comments in a single line should use `#`.
* Give a space after the `#`.
* Start the comment with an upper case letter.

    ```Ruby
    # Load the Rails application.
    require File.expand_path('../application', __FILE__)
    ```

### 7.2. Multi-line comment

* Comments in over one line should use `=begin` and `=end`.
* `=begin` and `=end` has to stay alone in the line.
* Don't use space between `=` and `begin` or `end`

    ```Ruby
    =begin
    Require the gems listed in Gemfile, including any gems
    you've limited to :test, :development, or :production.
    =end
    Bundler.require( *Rails.groups )
    ```

* Always jump one line between the comment and the line above.

     ```Ruby
     # Load the Rails application.
     require File.expand_path( '../application', __FILE__ )

     # Initialize the Rails application.
     Rails.application.initialize!
    ```

## 8. Blocks
### 8.1. One line Block

* One line blocks should use keys to surround them.
* Leave space between the instructions inside and out and the keys.

    ```Ruby
    it { should respond_to(:cnpj) }    
    ```   

### 8.2. Multiple lines Block

* Blocks with more than one line should start with `do` and close with `end`.
* Maintain the two spaces indentation in the block scope.

    ```Ruby
    RSpec.configure do |config|
      config.fixture_path = "#{::Rails.root}/spec/fixtures" 
      config.use_transactional_fixtures = true
    end
    ```

## 9. Constant

* Constant should start with an upper case letter.
* In case of more than one word, use the camel case standard.
* The name can use `_`.

## 10. Hashes

* Should not leave space in between the words and the keys.
* And leave one space between the words and the `=>` sign.
* In case of using common, leave one space after it.

    ```Ruby
    f.html{render :template => "errors/404", :status => 404}    
    ```

## 11. Symbols

* Should be written with lower case letter.
* Use signifcant name.
* In case of more than one word, split them with `_`.

    ```Ruby
    :cnpj, :corporate_name   
    ```

## 12. Control Flow

* Leave one space from the operators, before and after.
* Align the `if`, `else`, `unless` and `elsif`.
* `If` condition should always be followed by an `else`, as a default behavior. 

    ```Ruby
    if total_sum.payments_sum == enterprise.payments_sum
      return index + 1
    else
      # Nothing to do.
    end
    ```

    ```Ruby
    if user && user.authenticate( password )
      sign_in user
      redirect_to root_path
    else
      flash[:error] = "Login ou senha invalidos!"
      render :new
    end
    ```

## 13. Routes

* The syntax of the routes must use the symbol =>

    ```Ruby     
     def render_not_found
    respond_to do |f|
      f.html{ render :template => "errors/404", :status => 404 }
    end
    ```

## 14. Header

* The header always must have, file name, purpose file, license name, project name and the name of the university
    
    ```Ruby
    =begin
    File: pesquini.rb
    Purpose: Pesquini model
    License: GPL v3.
    Pesquini group 6
    FGA - UnB Faculdade de Engenharias do Gama - University of Brasilia
    =end 
    ```

## 15. CSS style

* Must have space before the braces   
    ```Ruby
           
    user.new { padding 20px; }
    ```
* The same standard must be used in files .rb and .css
***

## 16. Operators

* Leave one space from the operators, before and after.

    ```Ruby
    return index + 1
    
    value = value * 100.0 / total
    ```

## 17. Exception

* Use begin/rescue block to raise an exception.
* Align begin and rescue and indent with two spaces the conditions.

    ```Ruby
    begin
      check.save!
      check 
    rescue ActiveRecord::RecordInvalid
      check = check.refresh!
      check 
    end
    ```

* To treat method return will be raised an exception with a logger message to know the severity of the error.

    ```Ruby
    begin
      unless text = text.gsub( ",", " " ).to_f()
        logger.error("Payment value in wrong format: #{text}")
      end
    end  
    rescue StandardError::ArgumentError
      logger.error(" #{text}: " + Errno::EINVAL)
    end
    ```

* The **Errno** module will display the type of erro raised.

## 18. Logging

* The ruby class Logger will be use to output messages about the code.
* Below will be show the levels that can be use in the project.

|Level|Description|
|-----|-----------|
|FATAL|An unhandleable error that results in a program crash.|
|ERROR|A handleable error condition.|
|WARN|A warning.|
|INFO|Generic (useful) information about system operation.|
|DEBUG|Low-level information for developers.|

* The **error** level has to be evaluate to know when to treat the error.
* The **fatal** level has to be treat immediately.

