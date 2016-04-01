### Class

    # Class with information of sanctions.
    class Sanction < ActiveRecord::Base

### Method

    # Method that define all years to have sanctions on data.
    def self.all_years

    # Method that refresh enterprises searched by process number.
    def refresh! 

    # Method for calculating the percentage of sanctions. 
    def self.percentual_sanction(value)

### Variable

    years     # Variable that keeps years with data sanctions..
    total     # Variable that receives the full amount..
    value     # Variable that receives a percentage of the total value.
    s         # Variable that keeps the sanction finded by process.

