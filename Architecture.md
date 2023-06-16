# Bank Root
This is a demo project, it will probably go to my portfolio.
## Concept
Fake bank system, with client and admin authentications (JWT). 
A client can : 
- create an account
- view his balance
- send transfer to other account
An admin can : 
- Transfer demand validation

## Transfer
A microservice will be in charge to validate each transfer. Each validate transaction will be send to the microservice's queue.
Each transaction is validated one by one to avoid double spending or transfer amount greater than user's balance. 

## Architecture
![bank-root](https://github.com/yannis94/bank-root/assets/33447485/7a5f270e-2180-437c-a9de-0560c67c31fe)
