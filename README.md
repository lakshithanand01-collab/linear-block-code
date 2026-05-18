# Linear-Block-Code
# Aim

Write a simple python program to Generate Matrix, Codeword, Hamming weight, Syndrome matrix and find the error on received codeword using Linear block code. 

# Tools required

Python IDE with Numpy and Scipy

# Program

import numpy as np
pb = []
col = int(input("Enter the Parity bits : "))      # n-k
row = int(input("Enter the Message bits : "))     # k
for i in range(row):
    p = list(map(int, input(f"Enter row {i+1} (space separated) : ").split()))
    pb.append(p)
P = np.array(pb, dtype=int)
I_k = np.eye(row, dtype=int)
G = np.hstack((P, I_k))
print("\nGenerator Matrix (G):")
for r in G:
    print(" ".join(map(str, r)))
k = row
n = G.shape[1]
messages = np.array([[int(x) for x in format(i, f'0{k}b')] for i in range(2**k)])
codewords = np.mod(np.dot(messages, G), 2)
print("\nMessage   Codeword   Weight")
weights = []
for i in range(len(messages)):
    wt = np.sum(codewords[i])
    weights.append(wt)
    print(" ".join(map(str, messages[i])), "   ",
          " ".join(map(str, codewords[i])), "   ", wt)
d_min = np.min([w for w in weights if w != 0])
print("\nMinimum Hamming Distance:", d_min)
I_r = np.eye(col, dtype=int)
H = np.hstack((I_r, P.T))
print("\nParity Check Matrix (H):")
for r in H:
    print(" ".join(map(str, r)))
H_T = H.T
rc = list(map(int, input("\nEnter the received codeword : ").split()))
r = np.array(rc)
S = np.mod(np.dot(r, H_T), 2)
print("Syndrome :", " ".join(map(str, S)))
error = np.zeros(n, dtype=int)
for i in range(n):
    if np.array_equal(H_T[i], S):
        error[i] = 1
        break
print("Error Vector :", " ".join(map(str, error)))
corrected = np.mod(r + error, 2)
print("Corrected Codeword :", " ".join(map(str, corrected)))


# Output Waveform

<img width="592" height="493" alt="1" src="https://github.com/user-attachments/assets/17025b49-c914-45f1-a339-7fc6abfe65cf" />


VERIFICATION

<img width="900" height="1600" alt="WhatsApp Image 2026-05-18 at 1 59 49 PM" src="https://github.com/user-attachments/assets/d1fc80f6-737c-44a0-8a6d-66a3be21ef53" />


<img width="900" height="1600" alt="WhatsApp Image 2026-05-18 at 1 59 56 PM" src="https://github.com/user-attachments/assets/4e574ad7-1c4a-4391-93a5-bdd0c2609b42" />

# Results
Thus linear block code operation for the given input is successfully verified.`
