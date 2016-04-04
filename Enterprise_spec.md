## File: enterprise_spec.rb

### Class

* Class that does a unit test of class Enterprise

#### Variable list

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
