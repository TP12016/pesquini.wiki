***
# **Methods and variables list**

***

## RSpec

### *Model*

#### user_spec

##### Class

* Class that does a unit test of class user

##### Variable list

* @user, @aux
  
    ```Ruby
    @user = User.create(login: "teste_user", password:"password_teste")
    @aux = User.create(login: "teste_123", password:"password_teste")
    ```

> Instance variables

> Variable that is instantiated with the class User of file user.rb, and receives as parameters  login and password both are strings.         

##### Method list                    

* This section of code verify if @user was created correctly 
    
    ```Ruby
    it {
      expect(@user).to respond_to(:login, :type, :password_confirmation, :password)
    }
    it {
      expect(@user).to be_valid
    }
    ```

* This method bellow does others methods

    ```Ruby
    describe 'attribute' do
    # other methods
    end
    ```

### *Helper*

#### application_helper_spec

##### Class
* Class that does a unit test of class application_helper

##### Variable list
* This class doesn't have variable

##### Method list
* The methods bellow, does a unit test of class application_helper, with parameters notice, success, error and alert    
    ```Ruby        

    describe '#flash_class' do
      it "should return alert alert-info" do
        expect(flash_class(:notice)).to eq('alert alert-info')
      end
      it "should return alert alert-success" do
        expect(flash_class(:success)).to eq('alert alert-success')
      end
      it "should return alert alert-error" do
        expect(flash_class(:error)).to eq('alert alert-error')
      end
      it "should return alert alert-error" do
        expect(flash_class(:alert)).to eq('alert alert-error')
      end
    end
    ```

#### session_helper_spec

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
