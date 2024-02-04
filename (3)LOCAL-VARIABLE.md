//SPDX-Licence-Identifier: GPL -3.0

// SPDX-License-Identifier: MIT
pragma solidity >=0.8.0 < 0.9.0;

contract local
{
    string name = "Manish";  //state variable
    function store() pure public returns(uint) {
        string memory name = "Anish Raaz";
        uint age = 10;  //local variable
        return age;
    }
}