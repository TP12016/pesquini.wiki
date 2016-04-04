## File: application_helper_spec.rb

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
***