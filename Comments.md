### Comments

* The comments should be written in english.
* Comments in a single line should use "#".
* Give a space after the "#".
* Start the comment with a upper case letter.

        Example: # Load the Rails application.
                 require File.expand_path('../application', __FILE__)



* Comments in over one line should use "=begin" and "=end".
* "=begin" and "=end" has to stay alone in the line.
* Don't use space between "=" and "begin" or "end"

        Example: =begin
                 Require the gems listed in Gemfile, including any gems
                 you've limited to :test, :development, or :production.
                 =end
                 Bundler.require( *Rails.groups )

* Always jump one line between the comment and the line above.

        Example: # Load the Rails application.
                 require File.expand_path( '../application', __FILE__ )

                 # Initialize the Rails application.
                 Rails.application.initialize!
