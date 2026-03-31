# Minimal-Proxy-Clone-Factory
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract CloneFactory {
    address public implementation;

    event CloneCreated(address clone);

    constructor(address _implementation) {
        implementation = _implementation;
    }

    function createClone() public returns (address) {
        bytes20 targetBytes = bytes20(implementation);
        address clone;
        assembly {
            let cloneCode := mload(0x40)
            mstore(cloneCode, 0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)
            mstore(add(cloneCode, 0x14), targetBytes)
            mstore(add(cloneCode, 0x28), 0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000)
            clone := create(0, cloneCode, 0x37)
        }
        emit CloneCreated(clone);
        return clone;
    }
}
