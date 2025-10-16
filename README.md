# Project-
The best 
const marketplaceContract = new ethers.Contract(MARKETPLACE_ADDRESS, MARKETPLACE_ABI, signer);
const tx = await marketplaceContract.listNFT(tokenId, ethers.utils.parseEther("0.1"));
await tx.wait();
