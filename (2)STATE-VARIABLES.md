//SPDX-Licence-Identifier: GPL -3.0

// SPDX-License-Identifier: MIT
pragma solidity >=0.8.0 < 0.9.0;

contract State
{
    uint public age;
    uint public num;

  //First method for define the value of age
    constructor() public  {
        age  = 14;
        num = 20;
    }


    //Second method for define the value of age
    function setAge() public {
        age = 10;
    }


}