// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

/**
 * @title DecentralizedIdentityVerification
 * @dev A smart contract for decentralized identity management and verification
 * @author Blockchain Developer
 */
contract DecentralizedIdentityVerification {
    
    // State Variables
    address public owner;
    uint256 public totalIdentities;
    uint256 public totalVerifications;
    
    // Enums
    enum IdentityStatus { UNVERIFIED, VERIFIED, SUSPENDED }
    enum CredentialType { EDUCATION, EMPLOYMENT, GOVERNMENT, PROFESSIONAL, CUSTOM }
    
    // Structs
    struct Identity {
        address owner;
        string name;
        string dataHash; // Hash of personal data stored off-chain
        IdentityStatus status;
        uint256 createdAt;
        uint256 verifiedAt;
        uint256[] credentials;
    }
    
    struct Credential {
        uint256 id;
        address issuer;
        address holder;
        CredentialType credType;
        string title;
        string dataHash;
        bool isVerified;
        uint256 issuedAt;
        uint256 expiresAt;
    }
    
    // Mappings
    mapping(address => Identity) public identities;
    mapping(uint256 => Credential) public credentials;
    mapping(address => bool) public authorizedIssuers;
    mapping(address => uint256[]) public userCredentials;
    
    uint256 private credentialCounter;
    
    // Events
    event IdentityCreated(address indexed user, string name, uint256 timestamp);
    event IdentityVerified(address indexed user, address indexed verifier, uint256 timestamp);
    event CredentialIssued(uint256 indexed credentialId, address indexed issuer, address indexed holder);
    event CredentialVerified(uint256 indexed credentialId, address indexed verifier);
    event IssuerAuthorized(address indexed issuer, address indexed authorizer);
    
    // Modifiers
    modifier onlyOwner() {
        require(msg.sender == owner, "Only contract owner can perform this action");
        _;
    }
    
    modifier onlyIdentityOwner(address _identity) {
        require(msg.sender == _identity, "Only identity owner can perform this action");
        _;
    }
    
    modifier onlyAuthorizedIssuer() {
        require(authorizedIssuers[msg.sender] || msg.sender == owner, "Not authorized to issue credentials");
        _;
    }
    
    modifier identityExists(address _user) {
        require(bytes(identities[_user].name).length > 0, "Identity does not exist");
        _;
    }
    
    constructor() {
        owner = msg.sender;
        totalIdentities = 0;
        totalVerifications = 0;
        credentialCounter = 0;
        authorizedIssuers[msg.sender] = true;
    }
    
    /**
     * @dev Core Function 1: Create a new decentralized identity
     * @param _name User's name
     * @param _dataHash Hash of personal data (stored off-chain for privacy)
     */
    function createIdentity(
        string memory _name,
        string memory _dataHash
    ) external returns (bool) {
        require(bytes(_name).length > 0, "Name cannot be empty");
        require(bytes(_dataHash).length > 0, "Data hash cannot be empty");
        require(bytes(identities[msg.sender].name).length == 0, "Identity already exists for this address");
        
        identities[msg.sender] = Identity({
            owner: msg.sender,
            name: _name,
            dataHash: _dataHash,
            status: IdentityStatus.UNVERIFIED,
            createdAt: block.timestamp,
            verifiedAt: 0,
            credentials: new uint256[](0)
        });
        
        totalIdentities++;
        
        emit IdentityCreated(msg.sender, _name, block.timestamp);
        return true;
    }
    
    /**
     * @dev Core Function 2: Issue a credential to an identity
     * @param _holder Address of credential holder
     * @param _credType Type of credential
     * @param _title Credential title
     * @param _dataHash Hash of credential data
     * @param _expiresAt Expiration timestamp (0 for permanent)
     */
    function issueCredential(
        address _holder,
        CredentialType _credType,
        string memory _title,
        string memory _dataHash,
        uint256 _expiresAt
    ) external onlyAuthorizedIssuer identityExists(_holder) returns (uint256) {
        require(bytes(_title).length > 0, "Title cannot be empty");
        require(bytes(_dataHash).length > 0, "Data hash cannot be empty");
        require(_expiresAt == 0 || _expiresAt > block.timestamp, "Invalid expiration time");
        
        credentialCounter++;
        
        credentials[credentialCounter] = Credential({
            id: credentialCounter,
            issuer: msg.sender,
            holder: _holder,
            credType: _credType,
            title: _title,
            dataHash: _dataHash,
            isVerified: true,
            issuedAt: block.timestamp,
            expiresAt: _expiresAt
        });
        
        // Add credential to user's identity and tracking
        identities[_holder].credentials.push(credentialCounter);
        userCredentials[_holder].push(credentialCounter);
        
        emit CredentialIssued(credentialCounter, msg.sender, _holder);
        return credentialCounter;
    }
    
    /**
     * @dev Core Function 3: Verify an identity and its credentials
     * @param _user Address of identity to verify
     * @param _credentialIds Array of credential IDs to verify
     */
    function verifyIdentity(
        address _user,
        uint256[] memory _credentialIds
    ) external identityExists(_user) returns (bool) {
        require(_credentialIds.length > 0, "Must specify credentials to verify");
        
        Identity storage identity = identities[_user];
        bool allCredentialsValid = true;
        
        // Verify each credential
        for (uint256 i = 0; i < _credentialIds.length; i++) {
            uint256 credId = _credentialIds[i];
            require(credId <= credentialCounter && credId > 0, "Invalid credential ID");
            
            Credential storage cred = credentials[credId];
            require(cred.holder == _user, "Credential does not belong to this identity");
            
            // Check if credential is still valid
            if (!cred.isVerified || (cred.expiresAt > 0 && cred.expiresAt <= block.timestamp)) {
                allCredentialsValid = false;
                break;
            }
            
            emit CredentialVerified(credId, msg.sender);
        }
        
        // Update identity status if all credentials are valid
        if (allCredentialsValid && identity.status == IdentityStatus.UNVERIFIED) {
            identity.status = IdentityStatus.VERIFIED;
            identity.verifiedAt = block.timestamp;
            totalVerifications++;
            
            emit IdentityVerified(_user, msg.sender, block.timestamp);
        }
        
        return allCredentialsValid;
    }
    
    /**
     * @dev Authorize a new credential issuer
     * @param _issuer Address of the new issuer
     */
    function authorizeIssuer(address _issuer) external onlyOwner {
        require(_issuer != address(0), "Invalid issuer address");
        require(!authorizedIssuers[_issuer], "Issuer already authorized");
        
        authorizedIssuers[_issuer] = true;
        emit IssuerAuthorized(_issuer, msg.sender);
    }
    
    /**
     * @dev Revoke issuer authorization
     * @param _issuer Address of issuer to revoke
     */
    function revokeIssuer(address _issuer) external onlyOwner {
        require(authorizedIssuers[_issuer], "Issuer not authorized");
        authorizedIssuers[_issuer] = false;
    }
    
    /**
     * @dev Revoke a specific credential
     * @param _credentialId ID of credential to revoke
     */
    function revokeCredential(uint256 _credentialId) external {
        require(_credentialId <= credentialCounter && _credentialId > 0, "Invalid credential ID");
        Credential storage cred = credentials[_credentialId];
        require(
            msg.sender == cred.issuer || msg.sender == owner,
            "Only issuer or owner can revoke credential"
        );
        
        cred.isVerified = false;
    }
    
    /**
     * @dev Update identity status (owner only for moderation)
     * @param _user Address of user
     * @param _status New status
     */
    function updateIdentityStatus(address _user, IdentityStatus _status) 
        external 
        onlyOwner 
        identityExists(_user) 
    {
        identities[_user].status = _status;
    }
    
    /**
     * @dev Get identity information
     * @param _user Address of identity owner
     */
    function getIdentity(address _user) 
        external 
        view 
        identityExists(_user)
        returns (
            string memory name,
            string memory dataHash,
            IdentityStatus status,
            uint256 createdAt,
            uint256 verifiedAt,
            uint256[] memory credentialIds
        ) 
    {
        Identity storage identity = identities[_user];
        return (
            identity.name,
            identity.dataHash,
            identity.status,
            identity.createdAt,
            identity.verifiedAt,
            identity.credentials
        );
    }
    
    /**
     * @dev Get credential information
     * @param _credentialId ID of credential
     */
    function getCredential(uint256 _credentialId) 
        external 
        view 
        returns (
            address issuer,
            address holder,
            CredentialType credType,
            string memory title,
            string memory dataHash,
            bool isVerified,
            uint256 issuedAt,
            uint256 expiresAt
        ) 
    {
        require(_credentialId <= credentialCounter && _credentialId > 0, "Invalid credential ID");
        Credential storage cred = credentials[_credentialId];
        return (
            cred.issuer,
            cred.holder,
            cred.credType,
            cred.title,
            cred.dataHash,
            cred.isVerified,
            cred.issuedAt,
            cred.expiresAt
        );
    }
    
    /**
     * @dev Get all credentials for a user
     * @param _user Address of credential holder
     */
    function getUserCredentials(address _user) 
        external 
        view 
        returns (uint256[] memory) 
    {
        return userCredentials[_user];
    }
    
    /**
     * @dev Check if address is authorized issuer
     * @param _issuer Address to check
     */
    function isAuthorizedIssuer(address _issuer) external view returns (bool) {
        return authorizedIssuers[_issuer];
    }
    
    /**
     * @dev Get contract statistics
     */
    function getContractStats() 
        external 
        view 
        returns (uint256 identities, uint256 verifications, uint256 credentialsIssued) 
    {
        return (totalIdentities, totalVerifications, credentialCounter);
    }
    
    /**
     * @dev Check if identity exists
     * @param _user Address to check
     */
    function hasIdentity(address _user) external view returns (bool) {
        return bytes(identities[_user].name).length > 0;
    }
}
CONTRACT :
<img width="1920" height="1080" alt="Screenshot 2025-09-10 134500" src="https://github.com/user-attachments/assets/5da93830-1701-49a8-ab7f-45b89de80c1e" />


