Math.random()
- returns a random value between 0 and 1
- when multiplied with 100, the value returned will be between 0 and 100
- when trying to create a random event that has a chance to occur we can check if this random value is smaller than a particular set value
- example: if((Math.random() * 100) < 50)
- the above example with be true in 50% of the cases and false in the other 50%