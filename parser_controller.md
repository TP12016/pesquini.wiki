### Class

    # Class that manipulate the data to the application.
    class Parser::ParserController < ApplicationController

### Method

    # Empty method.
    def index()

    # Method that check's for empty ascii caracters in data file.
    def check_nil_ascii(text)

    # Method that check's the sanction date.
    def check_date(text)

    # Method that check and save the data.
    def check_and_save(c)

### Variable

    @@filename   # Variable that keeps the .csv file.
    c            # Variable that keeps the data saved.