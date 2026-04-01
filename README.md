# NFT-soul-score-score-attached-to-address-not-token-
NFT “soul score” (score attached to address, not token)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SoulScore {
    mapping(address => uint256) public score;

    function addScore(address u, uint256 s) public {
        score[u] += s;
    }
}
