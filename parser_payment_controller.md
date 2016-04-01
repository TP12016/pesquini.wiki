### Class

    # Class that checks the payment of the enterprises in the site with the file.
    class Parser::ParserPaymentController < Parser::ParserController

### Method

    # Empty method.
    def index()
    
    =begin
    This method recieves a string representing a payment value in the format 19,470.99.
    Then it takes off the comma (",") and parse it to float format as 19470.99.
    =end
    def check_value( text )

    # Import the data from the site.
    def import()

    # Method that check and save the data.
    def check_and_save( c )

### Variable

    @@filename    # Variable that keeps the .csv file.
    url           # Keeps the site url. 
    data          # Read the url and enterprise cnpj.
    csv           # Parser the CSV.
    c             # Variable that keeps the data saved.
    p             # Variable that keeps the new enterprise created.
