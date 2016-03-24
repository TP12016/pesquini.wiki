### Blocks

* One line blocks should use keys to surround them.
* Leave space between the instructions inside and out and the keys.

        Example: f.html { render :template => "errors/404", :status => 404 }

* Blocks with more than one line should start with "do" and close with "end".
* Maintain the two spaces in the block scope.

        Example: RSpec.configure do |config|
                   config.fixture_path = "#{::Rails.root}/spec/fixtures" 
                   config.use_transactional_fixtures = true
                 end
