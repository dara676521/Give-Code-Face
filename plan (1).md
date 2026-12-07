Mobile Money pseudocode

// Declare variables  
DECLARE amount, fee, total AS Float

// Step 1: Ask the user for their balance  
PRINT “Enter balance”  
INPUT balance 

// Step 2: Take input for the transfer amount  
PRINT "Enter transfer amount (GH₵):"  
INPUT amount

// Step 3: Validate the amount (reject zero or negative numbers)  
IF amount \<= 0 THEN  
    PRINT "Error: Invalid amount. Please enter a value within this range."  
ELSE  
    // Step 4: Apply fee bands  
   // Example: 1% fee for amounts up to GH₵1,000, 2% for amounts above GH₵1,000  
    IF amount \<= 1000 THEN  
        fee \= amount \* 0.01  
    ELSE  
        fee \= amount \* 0.02  
    ENDIF

   // Step 5: Calculate total (Amount \+ Fee)  
    total \= amount \+ fee

    //Step 6 : Show the breakdown  
    PRINT "--- Transaction Summary \---"  
    PRINT "Transfer Amount: GH₵", amount  
    PRINT "Fee Charged: GH₵", fee  
    PRINT "Total Amount to Pay: GH₵", total  
ENDIF  
