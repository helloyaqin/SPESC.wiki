# Examples

## Purchase

The following contract is about purchase. It's complex and close to the real-world contract. It shows what the smart contract we want to be.

It describes the terms and conditions that should be observed by both parties in the sale, the flow of funds and the handling of defaults.

```
#!SPESC
contract purchase{
	
	party seller{
		create()
		abort()
		confirmClaim()
		autoConfirm()
	}

	party buyer{
		confirmPurchase()
		confirmReceived()
		overtimeClaim()
		claim()
		revokeClaim()
	}
	
	external party logistics{
		arrive()
	}

	xxxDescription : goods
	
	term no1 : seller can create 
		while deposit $ xxxDescription::price*2.
	
	term no2 : buyer can confirmPurchase 
		when after seller did create 
		while deposit $ xxxDescription::price*2.
	
	term no3 : seller can abort 
		when before buyer did confirmPurchase 
		while withdraw $ xxxDescription::price*2.
	
	term no4 : logistics must arrive 
		when within 10 day after buyer did confirmPurchase.
	
	term no5 : buyer must confirmReceived 
		when within 7 day after logistics did arrive
		while
			withdraw $ xxxDescription::price
			transfer $ balance to seller.
	
	term no6 : buyer can claim 
		when within 7 day after logistics did arrive.
		
	term no7 : buyer can overtimeClaim 
		when after start + 10 day or after logistics did arrive.
	
	term no8 : seller can confirmClaim 
		when after buyer did claim or after buyer did overtimeClaim
		while transfer $ balance to buyer.
	
	term no9 : buyer can revokeClaim 
		when after buyer did claim or after buyer did overtimeClaim
		while
			withdraw $ xxxDescription::price
			transfer $ balance to seller.
		
	term no10 : seller can autoConfirm 
		when before buyer did claim and 7 day after logistics did arrive
		while
			withdraw $ xxxDescription::price
			transfer $ balance to seller.
	
	type goods{
		name : Name
		quantity : integer
		price : Money
		package : String
	}

}

```

##Lend

The following code is Simplified "WeiLend" from github.

// @creator of the original WeiFund code:

// Nick Dodson <thenickdodson@gmail.com>

// @forked to implement the WeiLend by:

// M. Terzi <ma.terzi@tiscali.it> ===> http://github.com/terzim

Start, lend, payout and return interest yield to funders. If goal is not reached and campaign is expired, contributers can get their donation refunded individuall. If goal is reached by alloted time, contributions can still be made. After a grace period, the beneficiary returns funds to the funders in installments at a given interest rate.

```
#! Solidity
pragma solidity ^0.4.11;

contract Lend {

    struct User
    {
        address addr;
        uint loanID;
    }

    struct Funder 
    {
        address addr;
        uint amount;
    }

    struct Loan 
    {
        bytes32 operationName;//use of money
        address beneficiary;//Borrower
        uint timelimit;//time limit of collecting money
        uint fundingGoal;//the amount borrower want to borrow
        uint amount;//the money collected now
        uint balance;//the Capital have to payback
        uint numFunders;
        uint interestRateM; // monthly         
        uint gracePeriod;//the period you don't have to pay the interest
        uint tenorM; // monthly//you have to pay back tenorM month later
        uint installment; // monthly//the interest have to payback
        bool confirmed;
        mapping (uint => Funder) funders;
        mapping (address => uint) toFunder;
    }
  
    uint public numLoans;
    mapping (uint => Loan) public loans;
    mapping (address => User) public users;
    

    //events are returned after functions are successfully called
    event onNewLoan(address indexed from, uint indexed lid);
    event onContribute(address indexed from, uint indexed lid, uint _value);
    event onPayout(address indexed from, uint indexed lid, uint _value);
    event onRefund(address indexed from, uint indexed lid, uint _value);
    event onpayInstallment(address indexed from, uint indexed lid, uint _value);
    event confirmLoan(address indexed from, uint indexed lid);

    function newLoan(bytes32 _operationName, address _beneficiary, uint _goal, uint _timelimit_m, uint _category, uint _interest_rate, uint _grace_period_m, uint _tenor_a) public 
    {
        
        if(_goal > 0 ){
            uint lid = numLoans++;
            Loan l = loans[lid];
            l.operationName = _operationName;
            l.beneficiary = _beneficiary;
            l.fundingGoal = _goal;
            l.timelimit = now + (_timelimit_m * 43200);
            l.interestRateM = _interest_rate / 12;
            l.gracePeriod = _grace_period_m * 43200;
            l.tenorM = _tenor_a * 12;
            User u = users[msg.sender];
            u.addr = msg.sender;
            u.loanID = lid;
            
            onNewLoan(msg.sender, lid);
        }
    }
 
    function contribute(uint _lid) public payable
    {
        Loan l = loans[_lid]; 

        if(l.timelimit >= now) {
            uint fid = l.numFunders++;
            Funder f = l.funders[fid];
            f.addr = msg.sender;
            f.amount = msg.value;
            l.amount += f.amount;
            l.toFunder[msg.sender] = fid;
            onContribute(msg.sender, _lid, l.amount);
        }
    }

    function refund(uint _lid) public payable
    {
        Loan l = loans[_lid];
        if (now > l.timelimit 
        && l.amount < l.fundingGoal && l.amount > 0){
            Funder f = l.funders[l.toFunder[msg.sender]];
            if(f.amount > 0){
                f.addr.send(f.amount);
                l.amount -= f.amount;
                onRefund(msg.sender, _lid, f.amount);
                f.amount = 0;
            }
        }
    }
    
    function confirm(uint _lid) public 
    {
        Loan l = loans[_lid];
        if (now > l.timelimit 
        && l.amount == l.fundingGoal && l.beneficiary == msg.sender){
            l.confirmed = true;
            confirmLoan(msg.sender,_lid);
        }
    }

    function payout(uint _lid) public payable
    {
        Loan l = loans[_lid];
        if (l.amount >= l.fundingGoal){
            
            l.beneficiary.send(l.amount);
            onPayout(msg.sender, _lid, l.amount);

            l.timelimit = l.timelimit + l.gracePeriod;
            l.installment = l.amount * ((l.interestRateM*((1+l.interestRateM)**(l.tenorM)))/(((1+l.interestRateM)**(l.tenorM))-1));
            l.balance = l.amount;
        }
    }

    function payback(uint _lid) public payable
    {
        Loan l = loans[_lid];
        if (msg.value != l.installment){
            msg.sender.send(msg.value);
            return;
        }

        if (now < l.timelimit) return;
        if (l.balance < 0) return;

        uint i = 0;
        uint n = l.numFunders;
        
        while(i<n){
            uint entitlement = l.installment*l.funders[i].amount/l.amount;
            l.funders[i].addr.send(entitlement);
            i++;
        }
        
        l.balance -= (l.installment -(l.balance*l.interestRateM)); 
        onpayInstallment(msg.sender, _lid, l.balance);

    }
}

```

This is how we describe it in SPESC.

```
#! SPESC
contract Lend{
	party User{
		loan : Loan
		SubmitLoanApplication(l : Loan)
		confirm()
		getHisLoan()
		payback()
	}
	
	party Funder{
		moneyFunded : Money
		moneyWillGet : Money
		Contribute(uid : User)
		refund(uid : User)
	}

	term no1 : User can SubmitLoanApplication.
	
	term no2 : Funder can Contribute 
		when before @uid::loan::timelimit
		while deposit $ value <= uid::loan::fundingGoal.
	
	term no3 : Funder can refund 
		when after @uid::loan::timelimit 
	and uid::loan::amount < uid::loan::fundingGoal
		while withdraw $ his::moneyFunded.
		
	term no4 : User must confirm 
		when within 3 day after his::loan::timelimit 
	and his::loan::amount = his::loan::fundingGoal.
	
	term no5 : User can getHisLoan 
		when after User did confirm 
		while withdraw $ his::loan::amount.
	
	term no6 : User must payback 
		when after User did confirm and before his::loan::tenorM
		while 
			deposit $ his::loan::balance + his::loan::installment
			transfer $ his::loan::funders:: moneyWillGet to his::loan::funders.
	
	type Loan 
    {
        operationName : Name//use of money
        beneficiary : User//Borrower
        timelimit : Date//time limit of collecting money
        fundingGoal : integer//the amount borrower want to borrow
        amount : integer//the money collected now
        balance : integer//the Capital have to pay back
        numFunders : integer
        interestRateM : integer// monthly  
        gracePeriod : integer//the period you don't have to pay the interest
        tenorM :  integer//monthly//you have to pay back tenorM month later
        installment : integer//monthly//the interest have to pay back
        funders : set Funder
    }
}

```

## OnlineVoting

This is an example of voting.

Chairperson start a voting, and voters vote with their token amount.

```
#! Solidity
pragma solidity ^0.4.11;

contract OnlineVoting{
    
    struct Voter {
        uint weight;
        uint tokens;
        bool voted;
        address delegate;
        uint vote;
    }

    struct Proposal {
        bytes32 name;
        uint voteCount;
    }

    address public chairperson;
    mapping(address => Voter) public voters;
    address[] votersAddress;

    Proposal[] public proposals;
    
    enum State { begin, end }
    State public state;
    uint stopTime;

    function OnlineVoting() public {
        chairperson = msg.sender;
        state = State.end;
        uint max = now*100;
        stopTime = max;
    }
    
    modifier onlyChairperson(){
        require(msg.sender == chairperson);
        _;
    }
    
    modifier onlyVoters(){
        require(voters[msg.sender].tokens > 0);
        _;
    }
    
    modifier inState(State _state) {
        require(state == _state);
        _;
    }

    function buyTokens() public payable {
        if(voters[msg.sender].tokens == 0){
            voters[msg.sender].tokens = msg.value;
            votersAddress.push(msg.sender);
        }else{
            voters[msg.sender].tokens += msg.value;
        }
    }
    
    function transferTokens(address to, uint money) onlyVoters() public{
        require(voters[msg.sender].tokens > money);
        voters[msg.sender].tokens -= money;
        voters[to].tokens += money;
    }
    
    function startProposal(bytes32[] proposalNames, uint duration) public
        onlyChairperson
        inState(State.end)
    {
        delete(proposals);
        for (uint i = 0; i < proposalNames.length; i++) {
            proposals.push(Proposal({
                name: proposalNames[i],
                voteCount: 0
            }));
        }
        for (i = 0; i < votersAddress.length; i++){
            voters[votersAddress[i]].weight = voters[votersAddress[i]].tokens;
            voters[votersAddress[i]].voted = false;
            voters[votersAddress[i]].delegate = 0;
            voters[votersAddress[i]].vote = 0;
        }
        state = State.begin;
        stopTime = now + duration;
    }

    function delegate(address to) public 
        onlyVoters
        inState(State.begin)
    {
        require(now < stopTime);
        Voter storage sender = voters[msg.sender];
        require(!sender.voted);
        require(to != msg.sender);

        while (voters[to].delegate != address(0)) {
            to = voters[to].delegate;
            require(to != msg.sender);
        }

        sender.voted = true;
        sender.delegate = to;
        Voter storage delegate = voters[to];
        if (delegate.voted) {
            proposals[delegate.vote].voteCount += sender.weight;
        } else {
            delegate.weight += sender.weight;
        }
    }

    function vote(uint proposal) public 
        onlyVoters
        inState(State.begin)
    {
        require(now < stopTime);
        
        Voter storage sender = voters[msg.sender];
        require(!sender.voted);
        sender.voted = true;
        sender.vote = proposal;
        proposals[proposal].voteCount += sender.weight;
    }
    
    function stopProposal() public
        onlyChairperson
        inState(State.begin)
    {
        require(now > stopTime);
        state = State.end;
    }
    
    function showWinningProposal() public view
        inState(State.end)
        returns (bytes32 winnerName)
    {
        uint winningVoteCount = 0;
        uint winningProposal;
        for (uint p = 0; p < proposals.length; p++) {
            if (proposals[p].voteCount > winningVoteCount) {
                winningVoteCount = proposals[p].voteCount;
                winningProposal = p;
            }
        }
        winnerName = proposals[winningProposal].name;
    }

}

```

```
#! SPESC
contract OnlineVoting{
		party voters{
			tokens : integer
			voted : boolean
			delegateTo : voters
			buyTokens()
			transferTokens(target : voters, amount : integer)
			delegate(target : voters)
			vote()
		}
	
		party chairPerson{
			startProposal(proposalNames : Name, duration : Date)
			stopProposal()
		}
	
		party everyone{
			checkWinningProposal()
		}
	
		voting : boolean
		stopTime : Date
	
		proposals : set Proposal
	
		term no1 : voters can buyTokens 
			while deposit $value > 0
			where this voter::tokens = this voter::tokens + value.

		term no2 : voters can transferTokens 
			when amount <= this voter::tokens
			where target::tokens = target::tokens + amount 
			and this voter::tokens = this voter::tokens - amount.
	
		term no3 : chairPerson can startProposal 
			when voting is false 
			where voting is true and stopTime = duration + now.
		
		term no4 : voters can delegate 
			when before @stopTime and target::*delegateTo isn't himself
			and voting is true and his::voted is false
			where his::voted is true.
		
		term no5 : voters can vote 
			when voting is true and his::voted is false and before @stopTime
			where his::voted is true.
	
		term no6 : chairPerson can stopProposal 
			when after @stopTime and voting is true
			where voting is false.
		
		term no7 : everyone can checkWinningProposal 
			when voting is false.
	
		type Proposal{
			name : Name
			voteCount : integer
		}
}

```