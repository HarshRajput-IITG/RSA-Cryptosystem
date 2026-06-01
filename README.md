# RSA Cryptosystem on FPGA using Verilog HDL

## Overview

This project implements the encryption and decryption stages of the RSA cryptosystem on an FPGA using Verilog HDL. The design enables secure transmission of binary messages through modular exponentiation, where a sender encrypts a message using a public key and the receiver decrypts it using the corresponding private key.

To achieve an efficient hardware implementation, the project utilizes the Montgomery Multiplication algorithm for modular arithmetic, eliminating costly division operations and enabling synthesizable realization of modular exponentiation on FPGA hardware.

## Features

* FPGA-based implementation of RSA encryption and decryption.
* Written entirely in Verilog HDL.
* Supports encryption and decryption of short binary messages.
* Hardware-efficient modular exponentiation using Montgomery Multiplication.
* Avoids non-synthesizable exponentiation operations.
* Designed and verified using Xilinx Vivado.

## RSA Workflow

1. The sender encrypts a binary message using the RSA public key.
2. Modular exponentiation is performed to generate the ciphertext.
3. The ciphertext is transmitted to the receiver.
4. The receiver decrypts the ciphertext using the RSA private key.
5. The original message is recovered.

## Montgomery Multiplication

Direct implementation of modular exponentiation requires repeated modular multiplications and expensive division operations. This project employs Montgomery Multiplication to perform modular arithmetic efficiently in hardware, significantly improving synthesizability and FPGA implementation feasibility.

## Tools and Technologies

* Verilog HDL
* FPGA Development Board
* Xilinx Vivado
* Digital Design and Computer Architecture Concepts
* Montgomery Multiplication Algorithm

## Results

The RSA encryption and decryption modules were successfully implemented and simulated in Xilinx Vivado. The design correctly performs modular exponentiation-based encryption and decryption while utilizing Montgomery Multiplication for efficient hardware execution.

## Future Improvements

* Support for larger RSA key sizes.
* Hardware optimization for higher throughput.
* Integration with UART for real-time communication.
* Performance comparison with alternative modular multiplication techniques.
