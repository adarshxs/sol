```
pragma solidity ^0.8.0;

contract TaskManager {
    // ---- Roles ----
    address public admin; // e.g., department head, insurer, lender

    constructor() {
        admin = msg.sender;
    }

    modifier onlyAdmin() {
        require(msg.sender == admin, "Only admin");
        _;
    }

    // ---- Data Types ----

    enum Status { Pending, InProgress, Completed, Rejected }

    struct Task {
        uint id;
        string description;
        address requester;   // resident, commuter, policyholder, etc.
        Status status;
        uint createdAt;
        uint budget;         // amount allocated or to be paid (in wei)
        bool paid;
    }

    uint public nextTaskId;
    mapping(uint => Task) public tasks;

    // ---- Events ----

    event TaskCreated(
        uint id,
        address indexed requester,
        string description,
        uint budget
    );

    event StatusUpdated(
        uint id,
        Status newStatus
    );

    event PaymentMade(
        uint id,
        address indexed from,
        uint amount
    );

    // ---- Core Functions ----

    // 1. Create a new task / request / claim / issue / loan
    function createTask(string memory _description, uint _budget) external {
        nextTaskId++;
        tasks[nextTaskId] = Task({
            id: nextTaskId,
            description: _description,
            requester: msg.sender,
            status: Status.Pending,
            createdAt: block.timestamp,
            budget: _budget,
            paid: false
        });

        emit TaskCreated(nextTaskId, msg.sender, _description, _budget);
    }

    // 2. Admin updates status (e.g., approved, in progress, completed)
    function updateStatus(uint _id, Status _status) external onlyAdmin {
        require(tasks[_id].id != 0, "Task not found");
        tasks[_id].status = _status;

        emit StatusUpdated(_id, _status);
    }

    // 3. Pay for a task (borrower paying loan, department paying contractor, etc.)
    function payForTask(uint _id) external payable {
        Task storage t = tasks[_id];
        require(t.id != 0, "Task not found");
        require(!t.paid, "Already paid");
        require(msg.value == t.budget, "Incorrect amount");
        require(
            t.status == Status.Completed,
            "Task must be completed before payment"
        );

        t.paid = true;
        // Here we just keep the funds in the contract.
        // In some scenarios, we could send to another address.

        emit PaymentMade(_id, msg.sender, msg.value);
    }

    // 4. Admin withdraws accumulated funds (optional)
    function withdraw(address payable _to, uint _amount) external onlyAdmin {
        require(_amount <= address(this).balance, "Not enough balance");
        _to.transfer(_amount);
    }
}
```
---
```
pragma solidity ^0.8.0;

contract WasteManagement {
    address public department;

    constructor() {
        department = msg.sender;
    }

    modifier onlyDepartment() {
        require(msg.sender == department, "Only department");
        _;
    }

    enum Status { Scheduled, InProgress, Collected, Disposed }

    struct PickupRequest {
        uint id;
        address resident;
        string location;
        string wasteType;
        uint scheduledTime;
        Status status;
        uint fee;
        bool paid;
    }

    uint public nextRequestId;
    mapping(uint => PickupRequest) public requests;

    event RequestCreated(uint id, address resident, string location, uint scheduledTime);
    event StatusUpdated(uint id, Status newStatus);
    event DisposalRecorded(uint id);
    event FeePaid(uint id, address from, uint amount);

    function createPickup(
        string memory _location,
        string memory _wasteType,
        uint _scheduledTime,
        uint _fee
    ) external {
        nextRequestId++;
        requests[nextRequestId] = PickupRequest({
            id: nextRequestId,
            resident: msg.sender,
            location: _location,
            wasteType: _wasteType,
            scheduledTime: _scheduledTime,
            status: Status.Scheduled,
            fee: _fee,
            paid: false
        });

        emit RequestCreated(nextRequestId, msg.sender, _location, _scheduledTime);
    }

    function updateStatus(uint _id, Status _status) external onlyDepartment {
        require(requests[_id].id != 0, "Not found");
        requests[_id].status = _status;
        emit StatusUpdated(_id, _status);
    }

    function recordDisposal(uint _id) external onlyDepartment {
        require(requests[_id].id != 0, "Not found");
        // we just emit an event to record disposal
        emit DisposalRecorded(_id);
    }

    function payFee(uint _id) external payable {
        PickupRequest storage r = requests[_id];
        require(r.id != 0, "Not found");
        require(!r.paid, "Already paid");
        require(msg.value == r.fee, "Wrong amount");
        r.paid = true;
        emit FeePaid(_id, msg.sender, msg.value);
    }
}
```
---
```
pragma solidity ^0.8.0;

contract InsuranceClaims {
    address public insurer;

    constructor() {
        insurer = msg.sender;
    }

    modifier onlyInsurer() {
        require(msg.sender == insurer, "Only insurer");
        _;
    }

    enum Status { Submitted, UnderReview, Approved, Rejected, Paid }

    struct Claim {
        uint id;
        address policyholder;
        uint policyId;
        string description;
        uint claimAmount;
        Status status;
    }

    uint public nextClaimId;
    mapping(uint => Claim) public claims;

    event ClaimSubmitted(uint id, address policyholder, uint policyId);
    event ClaimStatusUpdated(uint id, Status status);
    event ClaimPaid(uint id, uint amount);

    function submitClaim(uint _policyId, string memory _description, uint _amount) external {
        nextClaimId++;
        claims[nextClaimId] = Claim({
            id: nextClaimId,
            policyholder: msg.sender,
            policyId: _policyId,
            description: _description,
            claimAmount: _amount,
            status: Status.Submitted
        });

        emit ClaimSubmitted(nextClaimId, msg.sender, _policyId);
    }

    function updateStatus(uint _id, Status _status) external onlyInsurer {
        require(claims[_id].id != 0, "Claim not found");
        claims[_id].status = _status;
        emit ClaimStatusUpdated(_id, _status);
    }

    function payClaim(uint _id) external payable onlyInsurer {
        Claim storage c = claims[_id];
        require(c.id != 0, "Claim not found");
        require(c.status == Status.Approved, "Not approved");
        require(msg.value == c.claimAmount, "Wrong amount");

        c.status = Status.Paid;
        payable(c.policyholder).transfer(msg.value);

        emit ClaimPaid(_id, msg.value);
    }
}
```
---
```
pragma solidity ^0.8.0;

contract LoanRepayment {
    address public lender;

    constructor() {
        lender = msg.sender;
    }

    struct Loan {
        uint id;
        address borrower;
        uint principal;
        uint interestRate; // e.g. 10 = 10%
        uint totalDue;
        uint amountPaid;
        bool closed;
    }

    uint public nextLoanId;
    mapping(uint => Loan) public loans;

    event LoanCreated(uint id, address borrower, uint principal, uint totalDue);
    event PaymentMade(uint id, address borrower, uint amount);
    event LoanClosed(uint id);

    function createLoan(address _borrower, uint _principal, uint _interestRate) external {
        require(msg.sender == lender, "Only lender");
        nextLoanId++;

        // simple interest: principal + principal*rate/100
        uint interest = (_principal * _interestRate) / 100;
        uint total = _principal + interest;

        loans[nextLoanId] = Loan({
            id: nextLoanId,
            borrower: _borrower,
            principal: _principal,
            interestRate: _interestRate,
            totalDue: total,
            amountPaid: 0,
            closed: false
        });

        emit LoanCreated(nextLoanId, _borrower, _principal, total);
    }

    function repay(uint _id) external payable {
        Loan storage l = loans[_id];
        require(l.id != 0, "Loan not found");
        require(!l.closed, "Loan closed");
        require(msg.sender == l.borrower, "Not borrower");

        l.amountPaid += msg.value;
        emit PaymentMade(_id, msg.sender, msg.value);

        if (l.amountPaid >= l.totalDue) {
            l.closed = true;
            emit LoanClosed(_id);
        }
    }

    function withdraw(uint _amount) external {
        require(msg.sender == lender, "Only lender");
        require(_amount <= address(this).balance, "Not enough balance");
        payable(lender).transfer(_amount);
    }
}
```
