## File: session_helper_spec.rb

##### Class
* Class that does a unit test of login

##### Variable list
* user 

   ```Ruby
   user = User.new(login: 'sanjaninha', password: 'sanjana123')
   ``` 
            
> Local variable

> Variable that is instantiated with the class User of file user.rb, and receives as parameters  login and password both are strings.                                 

##### Method list

* This method verify if the current_user is equal @user(verifying in database)

    ```Ruby 

    describe '#current_user?' do
      context 'compared with @user' do
        it 'must return true' do
          expect(current_user).to eq(@user)
        end
      end
    end
    ```
* This method verify if user have success in sign out
   ```Ruby

    describe '#sign_out' do
      it 'the user should logout with success' do
        sign_in(user)
        sign_out
        expect(current_user).to be(nil)
      end
    end
    ```
* This method verify if the previous user have success in sing out, and if the next user can login
    
    ```Ruby

    describe '#signed_in?' do
      it "expect signout to clear current_user" do
        sign_in(user)
        sign_out
        expect(signed_in?).to be(false)
      end
    end
    ```
***