### Class

    # Class with information on enterprises.
    class Enterprise < ActiveRecord::Base

### Method

    # Method that informs the last penalty.
    def last_sanction

    # Method that informs the last payment received.
    def last_payment

    # Method that tells whether there were payments after a penalty. 
    def payment_after_sanction?

    # Method that refresh enterprises searched by CNPJ.
    def refresh! 

    # Method that organizes the companies position amount of sanctions. 
    def self.enterprise_position(enterprise)

    # Method shows that the most sanctioned companies.
    def self.most_sanctioned_ranking

### Variable

    sanction    # Variable tha keeps the sanction type data..
    payment     # Variable tha keeps the payment type data..
    enterprise_group    # Varible tha keeps the enterprise data.
    s             # Variable that keeps the sanction new created.
    e             # Variable that keeps the enterprise new created.

