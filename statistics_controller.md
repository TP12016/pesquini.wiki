### Class

    # Class that manipulates the datas to build the rankings. 
    class StatisticsController < ApplicationController

### Method

    # Empty method.
    def  index

    # Manipulates the data of the enterprises with more sanctions.
    def most_sanctioned_ranking

    # Manipulates the data of the most paid enterprises.
    def most_paymented_ranking

    # Group of enterprise sanction.
    def enterprise_group_ranking
   
    # Group of enterprise payment.
    def payment_group_ranking
    
    # Manipulate data to build the sanctions by state.
    def sanction_by_state_graph

    # Manipulate data to build the sanctions by type.
    def sanction_by_type_graph

    # Show total sanctions by state.
    def total_by_state()

    # Show total sanctions by type.
    def total_by_type()

### Variable

    @@states_list          # Keeps all states list.
    @@sanjana              # Keeps all sanctions years.
    @@sanction_type_list   # Keeps all sanctios type list.

    