## File: user_spec.rb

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

* This method bellow, does methods of login and password verification fields

     ```Ruby
     describe 'attribute' do       
       # login and password verification fields
     end
     ```

###### Login fields verification

* This method verify if login that was created, is on the rules

    ```Ruby 
             
    describe 'login' do
      #login fields verification
    end
    ```

* This method verify if login has more than 50 characters, if it had, will be not validate
    ```Ruby
    describe 'with more than 50 chars' do
      before { @user.login = 'a'*55 }
        it 'should not pass' do
        expect(@user).not_to be_valid
      end
    end
    ```
* This method verify if login is duplicate, if it is, will be not validate

    ```Ruby
    describe 'with duplicate login' do
      before { @user.login = @aux.login }
      it 'should not pass' do
        expect(@user).not_to be_valid
      end
    end
    ```
* This method verify if login field is blank, if it is, will be not validate
    
    ```Ruby
    describe 'blank field' do
      before {@user.login = nil }
      it 'should not pass' do
        expect(@user).not_to be_valid
      end
    end
    ```

###### Password fields verification

* This method verify if password that was created, is on the rules

    ```Ruby
    describe 'password' do
      # password fields verification
    end
    ```
* This method verify if password field is blank
   
    ```Ruby

    describe 'blank field' do
      before{ @user.password = nil }
      it 'should not pass' do
        expect(@user).not_to be_valid
      end
    end
    ```

* This method verify if password has less than 8 characters, if it had, will be not validate

    ```Ruby
    describe 'with less than 8 chars' do
      before { @user.password = 'c'*5 }
      it 'should not pass' do
        expect(@user).not_to be_valid					
      end
    end
    ```

### *Helper*

#### File: application_helper_spec.rb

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