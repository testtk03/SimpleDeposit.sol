# SimpleDeposit.sol
Base - Smart Contract Deployed by Remix SimpleDeposit.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleDeposit {
    mapping(address => uint) public deposits;

    function deposit() public payable {
        deposits[msg.sender] += msg.value;
    }

    function myDeposit() public view returns (uint) {
        return deposits[msg.sender];
    }
}
