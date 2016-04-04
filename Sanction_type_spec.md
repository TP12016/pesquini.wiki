## File: sanction_type_spec.rb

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

