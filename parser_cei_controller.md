### Class

    # Class that treats the parser data from file CEIS.
    class Parser::ParserCeiController < Parser::ParserController

### Method

    # Empty method.
    def index()

    # Method that check's for empty ascii caracters in data file.
    def check_nil_ascii( text )

    # Method that check's the sanction date. 
    def check_date( text )

    # Method that import the .csv file with the data.
    def import() 

    # Method that take and create the state. 
    def build_state( row_data )

    # Method that take and create the sanction.
    def build_sanction_type( row_data )

    # Method that take and create the the enterprise.
    def build_enterprise( row_data )

    # Method that create sanction.
    def build_sanction( row_data, sanction_type, state, enterprise )

    # Method that check and save the data.    
    def check_and_save( c )

### Variable

    @@filename    # Variable that keeps the .csv file.
    xd
    sanction_type # Varible tha keeps the sanction type data.
    state         # Varible tha keeps the state data.
    enterprise    # Varible tha keeps the enterprise data.
    s             # Variable that keeps the state new created.
    s             # Variable that keeps the sanction new created.
    e             # Variable that keeps the enterprise new created.
    c             # Variable that keeps the data saved.

