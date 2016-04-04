## File: payment_spec.rb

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
