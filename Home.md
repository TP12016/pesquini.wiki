### Wiki

# Pesquini

### Integrantes

|Nome                    |Matrícula |
|------------------------|----------|
|Ana Carolina Lopes da Silva|09/0078659|
|Cristiano Costa de Sousa|10/44320|
|Marcelo Martins|13/0143928|
|Ygor Torres|13/0138302|

## Table of Contents

* [Source Code Layout](#source-code-layout)
* [Syntax](#syntax)
* [Naming](#naming)
* [Comments](#comments)
  * [Comment Annotations](#comment-annotations)
* [Classes](#classes--modules)
* [Exceptions](#exceptions)
* [Collections](#collections)
* [Strings](#strings)
* [Regular Expressions](#regular-expressions)
* [Percent Literals](#percent-literals)
* [Metaprogramming](#metaprogramming)
* [Misc](#misc)
* [Tools](#tools)

## Source Code Layout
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

## CLASSES

### Class name

* The name of a class should start with an uppercase letter.

    ```Ruby        
    Example: class State
    ```

* And has to use CamelCase standard.

    ```Ruby    
    Example: class SanctionType
    ```

### Spaces

* In class scope, start giving two spaces.

    ```Ruby
    Example: class UsersController < ApplicationController
               def new
                 @user = User.new
               end
             end
    ```

- [[Method]]
- [[Variables]]
- [[Comments]]
- [[Blocks]]
- [[Constant]]