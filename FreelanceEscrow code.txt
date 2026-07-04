// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract FreelanceEscrow {

    address public owner;
    uint public jobCount;

    constructor() {
        owner = msg.sender;
    }

    struct Job {
        uint id;
        address payable client;
        address payable freelancer;
        string title;
        uint payment;
        bool isAssigned;
        bool isCompleted;
        bool isPaid;
    }

    mapping(uint => Job) public jobs;

    event JobPosted(uint jobId, address client, uint payment);
    event JobAccepted(uint jobId, address freelancer);
    event WorkCompleted(uint jobId);
    event PaymentReleased(uint jobId, address freelancer);

    // Client posts job with escrow payment
    function postJob(string memory _title) public payable {

        require(msg.value > 0, "Payment required");

        jobCount++;

        jobs[jobCount] = Job(
            jobCount,
            payable(msg.sender),
            payable(address(0)),
            _title,
            msg.value,
            false,
            false,
            false
        );

        emit JobPosted(jobCount, msg.sender, msg.value);
    }

    // Freelancer accepts job
    function acceptJob(uint _jobId) public {

        Job storage job = jobs[_jobId];

        require(!job.isAssigned, "Already assigned");

        job.freelancer = payable(msg.sender);
        job.isAssigned = true;

        emit JobAccepted(_jobId, msg.sender);
    }

    // Freelancer marks work completed
    function markCompleted(uint _jobId) public {

        Job storage job = jobs[_jobId];

        require(msg.sender == job.freelancer, "Only freelancer");
        require(job.isAssigned, "Job not assigned");

        job.isCompleted = true;

        emit WorkCompleted(_jobId);
    }

    // Client releases payment
    function releasePayment(uint _jobId) public {

        Job storage job = jobs[_jobId];

        require(msg.sender == job.client, "Only client");
        require(job.isCompleted, "Work not completed");
        require(!job.isPaid, "Already paid");

        job.isPaid = true;

        job.freelancer.transfer(job.payment);

        emit PaymentReleased(_jobId, job.freelancer);
    }

    // View job details
    function getJob(uint _jobId) public view returns(
        uint id,
        address client,
        address freelancer,
        string memory title,
        uint payment,
        bool isAssigned,
        bool isCompleted,
        bool isPaid
    ){
        Job memory job = jobs[_jobId];

        return (
            job.id,
            job.client,
            job.freelancer,
            job.title,
            job.payment,
            job.isAssigned,
            job.isCompleted,
            job.isPaid
        );
    }
}