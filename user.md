### Class

    # Class that receives information for user login.
    class User < ActiveRecord::Base

### Method

    # Method that generates a random token for password recovery.
    def User.new_remember_token

    # Method that compile token.
    def User.digest(token)

### Variable

    validates    # Variable that responsible for receiving the validation information.

