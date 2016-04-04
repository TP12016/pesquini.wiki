***
# **Methods and variables list**

***

## RSpec

### *Model*

#### File: enterprise_spec.rb

##### Class

* Class that does a unit test of class Enterprise

##### Variable list

* @enterprise, @sanction, @payment, @e

    ```Ruby
    @enterprise = Enterprise.new
    @sanction = Sanction.new
    @payment = Payment.new
    @enterprise.cnpj = "555"
    @enterprise.corporate_name = "Samsung"

    @sanction.initial_date = "01/02/2010".to_date
    @sanction.enterprise_id = @enterprise.id

    @payment.sign_date = "01/02/2011".to_date
    @payment.enterprise_id = @enterprise.id

    @e = Enterprise.new
    @e.cnpj = "12575431567543"    
    ```

> Instance variables

> Variable that is instantiated with the class Enterprise, Payment and Sanction of file enterprise.rb, sanction_type.rb, payment.rb, receives as parameters are string.

##### Method list

* Only declaration

    ```Ruby
    before do
      @enterprise = Enterprise.new
      @sanction = Sanction.new
      @payment = Payment.new
      @enterprise.cnpj = "555"
      @enterprise.corporate_name = "Samsung"
      @enterprise.save

      @sanction.initial_date = "01/02/2010".to_date
      @sanction.enterprise_id = @enterprise.id
      @sanction.save

      @payment.sign_date = "01/02/2011".to_date
      @payment.enterprise_id = @enterprise.id
      @payment.save
    end
    ```

* This session of code, verify if enterprise was create correctly

    ```Ruby
    subject { @enterprise }
      it { should respond_to(:cnpj) }
      it { should respond_to(:corporate_name) }
    it { should be_valid }
    ``` 

* This method verify if cnpj process number hasn't have duplication
    
     ```Ruby
     describe "uniqueness validation of cnpj" do
       # validation of cnpj
     end
     ```

###### Validation of cnpj

* This method verify if cnpj is unique, if it is, will be validate

    ```Ruby
    describe "unique cnpj" do
      it "should be_valid" do
        uniqueness_enterprise = Enterprise.new
        uniqueness_enterprise.cnpj = "1234" 
        expect(uniqueness_enterprise).to be_valid
      end
    end
    ```

* This method verify if cnpj is duplicated, if it is, will be not validate

    ```Ruby
    describe "duplicated cnpj" do
      it "should not be_valid" do
        duplicated_enterprise = Enterprise.new
        duplicated_enterprise.cnpj = "555"
        expect(duplicated_enterprise).not_to be_valid
      end
    end
    ```
* This method verify if have any payment after the sanction

    ```Ruby
    describe "#payment_after_sanction" do
      #verify f have any payment after sanction
    end 
    ```
* This method verify if doesn't have any sanction or any payment, if doesn't have, will return false
   
    ```Ruby
    it "should return false if have any sanction or any payment" do
      e = Enterprise.new
      expect(e.sanctions.count).to be(0)
      expect(e.payments.count).to be(0)
      expect(e.payment_after_sanction?).to be false
    end
    ```

* This method verify if doesn't have payment after sanction, if doesn't have, will return false   

    ```Ruby
    it "should return false if don't have payment after sanction" do
      expect(@enterprise.payment_after_sanction?).to be false
    end
    ```
* This method verify if have any payment after sanction, if have, will return true

    ```Ruby
    it "should return true if have  payment after sanction" do
      @sanction.initial_date = "01/02/2015".to_date
      @sanction.save
      expect(@enterprise.payment_after_sanction?).to be true
    end
    ```

* This method verify the position of the enterprise, and if have only one, will return position 1

    ```Ruby
    describe "#self.enterprise_position" do
      it "should return 1 if there is only 1 enterprise" do
        e = Enterprise.new
        e.sanctions_count = 10000
        e.save

        expect(Enterprise.enterprise_position(e)).to eq(1);
      end
    end
    ```

* This method performs a refresh, to do a comparison
    
    ```Ruby
    describe "#refresh!" do
      # Comparison methods
    end
    ```

* This method just do a declaration in method refresh

    ```Ruby
    before do
      @e = Enterprise.new
      @e.cnpj = "12575431567543"
      @e.save
    end
    ```
* This method return enterprise if it parameters is equals

    ```Ruby
    it "should return enterprise" do
      expect(@e.refresh!).to eq(@e);
    end
    ```
* This method doesn't return other enterprise if the parameters is not equals

    ```Ruby
    it "should not return other enterprise" do
      expect(@e.refresh!).not_to eq(@enterprise);
    end 
    ```

#### File: payment_spec.rb

##### Class

* Class that does a unit test of class Payment

##### Variable list

* @payment, @p

    ```Ruby
    @payment = Payment.new
    @payment.process_number = "1"
    @p = Payment.new
    @p.process_number = "437924"
    ```

> Instance variables

> Variable that is instantiated with the class Payment of file payment.rb, receives as parameters process number and is string.

##### Method list

* Only declaration

    ```Ruby
    before do
      @payment = Payment.new
      @payment.process_number = "1"
      @payment.save
    end
    ```

* This session of code, verify if payment was create correctly

    ```Ruby
    subject {@payment}
      it { should respond_to(:process_number) }
    it { should be_valid }
    ``` 

* This method verify if payment process number hasn't have duplication
    
     ```Ruby
     describe "uniqueness validation of process_number" do
       # validation of process number
     end
     ```

###### Validation of process number

* This method verify if process number is unique, if it is, will be validate

    ```Ruby
    describe "unique process_number" do
      it "should be_valid" do
        uniqueness_payment = Payment.new
        uniqueness_payment.process_number = "7" 
        expect(uniqueness_payment).to be_valid
      end
    end
    ```

* This method verify if process number is duplicated, if it is, will be not validate

    ```Ruby
    describe "duplicated process_number" do
        it "should not be_valid" do
        duplicated_payment = Payment.new
        duplicated_payment.process_number = "1" 
        expect(duplicated_payment).not_to be_valid
      end
    end
    ```
* This method performs a refresh, to do a comparison
    
    ```Ruby
    describe "#refresh!" do
      # Comparison methods
    end
    ```

* This method just do a declaration in method refresh

    ```Ruby
    before do
      @p = Payment.new
      @p.process_number = "437924"
      @p.save
    end
    ```
* This method return payment if it parameters is equals

    ```Ruby
    it "should return Payment" do
      expect(@p.refresh!).to eq(@p);
    end
    ```
* This method doesn't return other payment if the parameters is not equals

    ```Ruby
    it "should not return other Payment" do
      expect(@p.refresh!).not_to eq(@payment);
    end 
    ```


#### File: sanction_type_spec.rb

##### Class

* Class that does a unit test of class SanctionType

##### Variable list

* @sanction_type, @s

    ```Ruby
    @sanction_type = SanctionType.new
    @sanction_type.description = "Proibição - Lei Eleitoral"
    @s = SanctionType.new
    @s.description = "Teste 1"
    ```

> Instance variables

> Variable that is instantiated with the class State of file sanction_type.rb, receives as parameters description and is string.

##### Method list

* Only declaration

    ```Ruby
    before do
      @sanction_type = SanctionType.new
      @sanction_type.description = "Proibição - Lei Eleitoral"
      @sanction_type.save
    end
    ```

* This session of code, verify if sanction_type was create correctly

    ```Ruby
    subject {@sanction_type}
      it { should respond_to(:description) }
    it { should be_valid }
    ``` 

* This method verify if sanction type description hasn't have duplication
    
     ```Ruby
     describe "uniqueness validation of description" do
       # validation of description
     end
     ```

###### Validation of description

* This method verify if description is unique, if it is, will be validate

    ```Ruby
    describe "unique description" do
      it "should be_valid" do
        uniqueness_sanction_type = SanctionType.new
        uniqueness_sanction_type.description = "Inidoneidade - Lei de Licitações" 
        expect(uniqueness_sanction_type).to be_valid
      end
    end
    ```

* This method verify if description is duplicated, if it is, will be not validate

    ```Ruby
    describe "duplicated description" do
        it "should not be_valid" do
        duplicated_sanction_type = SanctionType.new
        duplicated_sanction_type.description = "Proibição - Lei Eleitoral" 
        expect(duplicated_sanction_type).not_to be_valid
      end
    end
    ```
* This method performs a refresh, to do a comparison
    
    ```Ruby
    describe "#refresh!" do
      # Comparison methods
    end
    ```

* This method just do a declaration in method refresh

    ```Ruby
    before do
      @s = SanctionType.new
      @s.description = "Teste 1"
      @s.save
    end
    ```
* This method return sanction type if it parameters is equals

    ```Ruby
    it "should return SanctionType" do
      expect(@s.refresh!).to eq(@s);
    end
    ```
* This method doesn't return other sanction type if the parameters is not equals

    ```Ruby
    it "should not return other SanctionType" do
      expect(@s.refresh!).not_to eq(@sanction_type);
    end
    ```


#### File: state_spec.rb

##### Class

* Class that does a unit test of class State

##### Variable list

* @state, @s

    ```Ruby
    @state = State.new
    @state.abbreviation = "DF1"
    @s = State.new
    @s.abbreviation = "Es_Teste"
    ```

> Instance variables

> Variable that is instantiated with the class State of file state.rb, receives as parameter abbreviation and is string. 

##### Method list    

* Only declaration

    ```Ruby
    before do
      @state = State.new
      @state.abbreviation = "DF1"
      @state.save
    end
    ```

* This session code, just verify if @state was create with success

    ```Ruby
    subject {@state}
      it { should respond_to(:abbreviation) }
      it { should respond_to(:id) }
      it { should respond_to(:code) }
      it { should respond_to(:name) }
    it { should be_valid }
    ```

* This method verify if state abbreviation hasn't have duplication
    
     ```Ruby
     describe "uniqueness validation of abbreviation" do
       # validation of abbreviation
     end
     ```

###### Validation of abbreviation

* This method verify if abbreviation is unique, if it is, will be validate

    ```Ruby
    describe "unique abbreviation" do
      it "should be_valid" do
        uniqueness_state = State.new
        uniqueness_state.abbreviation = "SP1"
        uniqueness_state.save 
        expect(uniqueness_state).to be_valid
      end
    end
    ```

* This method verify if abbreviation is duplicated, if it is, will be not validate

    ```Ruby
    describe "duplicated abbreviation" do
        it "should not be_valid" do
        duplicated_state = State.new
        duplicated_state.abbreviation = "DF1" 
        expect(duplicated_state).not_to be_valid
      end
    end
    ```
* This method performs a refresh, to do a comparison
    
    ```Ruby
    describe "#refresh!" do
      # Comparison methods
    end
    ```

* This method just do a declaration in method refresh

    ```Ruby
    before do
        @s = State.new
        @s.abbreviation = "Es_Teste"
        @s.save
    end
    ```
* This method return state if it parameters is equals

    ```Ruby
    it "should return state" do
        expect(@s.refresh!).to eq(@s);
    end
    ```
* This method doesn't return other state if the parameters is not equals

    ```Ruby
    it "should not return other state" do
        expect(@s.refresh!).not_to eq(@state);
    end 
    ```



#### File: user_spec.rb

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

#### File: session_helper_spec.rb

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
