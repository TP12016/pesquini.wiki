### Method name

* Method's name should start with lowercase letter.
* If it has more than one word, they have to be separated by an underline.

        Example: def last_sanction, def payment_after_sanction?

* All methods should be followed by parentheses, unless it's a kernel method.
* Even if it doesn't has an argument.

         Example: def last_sanction(), def payment_after_sanction?()

### Method argument

* Method argument should have space in between the parentheses.
* And none space between the method name and the parentheses of the argument.

        Example:  def self.enterprise_position( enterprise )

* Argument's name should also start with lowercase letter.
* And be separated by underline if it has more than one word.

        Example: cookies.delete( :remember_token )

### Spaces

* Start the scope of a method giving two spaces.

        Example: def new()
                   @user = User.new
                 end
