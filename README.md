# Emergency-Stop
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract EmergencyStop {
    address public owner;
    bool public stopped = false;

    constructor() {
        owner = msg.sender;
    }

    modifier notStopped() {
        require(!stopped, "Contract is stopped");
        _;
    }

    function emergencyStop() public {
        require(msg.sender == owner, "Only owner");
        stopped = true;
    }

    function resume() public {
        require(msg.sender == owner, "Only owner");
        stopped = false;
    }

    function protectedFunction() public notStopped {
        // code here
    }
}
