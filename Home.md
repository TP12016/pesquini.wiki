# Pesquini

### Integrantes

|Nome                    |Matrícula |
|------------------------|----------|
|Ana Carolina Lopes da Silva|09/0078659|
|Cristiano Costa de Sousa|10/44320|
|Marcelo Martins|13/0143928|
|Ygor Torres|13/0138302|

## Style Sheet
### Table of Contents

1. [Source Code Layout](#source-code-layout)
2. [Class](#class)
3. [Method](#method)
4. [Variables](#variables)
5. [Comments](#comments)
6. [Blocks](#blocks)
7. [Constant](#constant)
8. [Hashes](#hashes)
9. [Symbols](#symbols)
10. [Control Flow](#control-flow)

## 1. Source Code Layout
* Use soft-tabs with a two space indent.
* Keep lines fewer than 80 characters.
* Never leave trailing whitespace.
* Use `UTF-8` as the source file encoding.
* Use two **spaces** per indentation level (aka soft tabs). No hard tabs.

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

## 2. CLASS

### 2.1. Class name

* The name of a class should start with an upper case letter.

    ```Ruby        
    class State
    ```

* And has to use CamelCase standard.

    ```Ruby    
    class SanctionType
    ```

### 2.2. Spaces

* In class scope, start giving two spaces to indentation.

    ```Ruby
    class UsersController < ApplicationController
      def new
        @user = User.new
      end
    end
    ```

## 3. METHOD
### 3.1. Method name

* Method's name should start with lower case letter.
* If it has more than one word, split them with `_`.

    ```Ruby
    def last_sanction, def payment_after_sanction?
    ```

* All methods should be followed by parentheses, unless it's a kernel method.
* Even if it doesn't has an argument.

    ```Ruby
    def last_sanction(), def payment_after_sanction?()
    ```

### 3.2. Method argument

* Method argument should have space in between the parentheses.
* And none space between the method name and the parentheses of the argument.

    ```Ruby
    def self.enterprise_position( enterprise )
    ```

* Argument's name should also start with lowercase letter.
* And split them with `_`, if it has more than one word.

    ```Ruby
    cookies.delete( :remember_token )
    ```

### 3.3. Spaces

* Start the scope of a method giving two spaces to indentation.

    ```Ruby
    def new()
      @user = User.new
    end
    ```

## 4. VARIABLES
## 4.1. Variable Name

* Variable name should start with lower case letter.
* And if it's more than one word, split them with `_`.
* Always initialize the variables.

    ```Ruby
    @current_user = user, @user = User.new
    ```
          
## 5. COMMENTS
### 5.1. One line comment

* The comments should be written in english.
* Comments in a single line should use `#`.
* Give a space after the `#`.
* Start the comment with an upper case letter.

    ```Ruby
    # Load the Rails application.
    require File.expand_path('../application', __FILE__)
    ```

### 5.2. Multiple lines comment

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

## 6. BLOCKS
### 6.1 One line Block

* One line blocks should use keys to surround them.
* Leave space between the instructions inside and out and the keys.

    ```Ruby
    it { should respond_to(:cnpj) }    
    ```   

### 6.2 Multiple lines Block

* Blocks with more than one line should start with `do` and close with `end`.
* Maintain the two spaces indentation in the block scope.

    ```Ruby
    RSpec.configure do |config|
      config.fixture_path = "#{::Rails.root}/spec/fixtures" 
      config.use_transactional_fixtures = true
    end
    ```

## 7. CONSTANT

* Constant should start with an upper case letter.
* In case of more than one word, use the camel case standard.
* The name can use `_`.

## 8. HASHES

* Should not leave space in between the words and the keys.
* And leave one space between the words and the `=>` sign.
* In case of using common, leave one space after it.

    ```Ruby
    f.html{render :template => "errors/404", :status => 404}    
    ```

## 9. Symbols

* Should be written with lower case letter.
* In case of more than one word, split them with `_`.

    ```Ruby
    :cnpj, :corporate_name   
    ```

## 10. Control Flow

* Use the two space indentation in control flow.
* Leave one space from the operators, before and after.
* Align the `if`, `else`, etc.

    ```Ruby
    if a.payments_sum == enterprise.payments_sum
      return index + 1 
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
  