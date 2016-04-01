### Module

    # Module with login helpers.
    module SessionsHelper

### Method

    # Method that user login information.
    def sign_in user

    # Method that...
    def current_user=(user)

    # Method that check user logged.
    def authorize

    # Method that user sign out.
    def sign_out

### Variable

    remember_token     # Variable to receives user password.
    cookies.permanent  # Variable to keep the user logged in.
    user.update_attribute     # Variable to update user info.
    self.current_user     # Variable for check the correct user logged in.
