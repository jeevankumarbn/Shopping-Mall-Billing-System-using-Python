print("------ SHOPPING BILL ------")

customerName = input("Customer Name: ")
purchasedAmount = 2500
print("Original Amount: ",purchasedAmount)


if(purchasedAmount >= 2000):
    discountAmount = ((purchasedAmount /100)*10)
    print("Discount: ",discountAmount)

    totalAmount = purchasedAmount - discountAmount
    gstAmount = ((totalAmount / 100)*5)
    print("GST: ",gstAmount)
    
    finalAmount = (gstAmount + totalAmount)
    print("Final Amount: ",finalAmount)

else:
    print("No Discount is Available.")

print("---------------------------")
    
