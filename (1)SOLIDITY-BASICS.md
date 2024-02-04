//SPDX-Licence-Identifier: GPL -3.0

// SPDX-License-Identifier: MIT
pragma solidity >=0.8.0 < 0.9.0;

contract Identity
{
    string name;
    uint age;

    constructor() public  {
        name = "Ansih";
        age = 19;
    }

    function getName() view public returns(string memory){
        return name;
    }

    function getAge() view public returns(uint){
        return age;
    }

}