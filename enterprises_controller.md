### Class

    # Class that manipulates enterprises data.
    class EnterprisesController < ApplicationController

### Method

    # Method that manipulates enterprises search.
    def index
    
    # Method to show enterprises attributes.
    def show
   
    # Method that manipulates the payments to the enterprise.
    def enterprise_payment_position(enterprise)
 
### Variable

    @search            # Variable use to keep the search of a enterprise.
    @enterprises       # Variable to show the result of the search.
    @per_page          # Keeps how many results of the enterprise search ca be show in on page.
    @page_num          # Calculate the page number.
    @enterprise        # Keeps yhe enterprise found in the search.
    @collection        # Keeps the sanctions of the enterprise.
    @payments          # Keeps the payments of the enterprise.
    @sanctions         # Keeps the collections, that has the sanctions. 
    @payment_position  # Keeps the position of the enterprise by it's payments received.
    @position          # Keeps the enterprise in general.
    p                  # Keeps the enterprise featured by it's payment.
