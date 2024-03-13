# Incident Report - Blocking of AWS Services Free-Tier Account

## Summary
• **Date and Time:** 09 March 2024
• **Affected System/Service:** Unable to access AWS services.
• **Description:** On March 9th, 2024, the AWS services were inaccessible due to an issue with the newly created free-tier account. Despite attempts to resolve the matter by sending emails, the issue was not resolved, and the account was suspended as a result of the inability to pay the initial usage fee of $10 for the EC2 instances. The account holder received an email requesting verification, with a deadline of March 11th, 2024 to comply.

## Details
### Sequence of Events:
• **On March 6th, 2024,** an AWS Free Tier Account was created with an empty N26 Virtual Card, which is similar to a Revolut Card.
• **On the same day,** [Sushmitha] created EC2 instances without waiting for 24 hours, allocating non-free services, such as large memory and CPU power, for the formation of a Kubernetes cluster. The creation of a Kubernetes cluster requires three EC2 instances, but she was only able to create two, and AWS did not allow the creation of another EC2 instance with non-free services. Consequently, a Query Request was raised to AWS.
• **On March 7th, 2024,** access to certain services of the created EC2 instances was still not available.
• **On March 8th, 2024,** another Query Request was raised by [Neeharica]. However, there was no response from AWS.
• **On March 9th, 2024,** a $10 bill was generated and deducted from [Neeharica]'s account, but the transaction was rejected due to 
insufficient funds.
• **Later that day,** [Neeharica] received an email stating that the account had been suspended and required further verification of the account 
holder's details and credit card information.**_ A deadline of March 11th, 2024, was provided._**
• As [Neeharica] had already provided the card details to the previously blocked AWS free tier account for the team, she did not proceed with the verification process to avoid any further complications.

## Impact
• **Duration:** The impact duration was 4 days
•** Affected Users/Customers:** The Studio-Ghibli team encountered challenges that hindered further progress in the Deployment process.
• **Consequences:** Due to the service interruption and downtime, the website's users experienced a decline in trust. The additional time required to resolve the deployment failure only worsened the situation, leading to a decrease in customer loyalty and ultimately, customer churn. This negative impact on customer satisfaction had a detrimental effect on the website's competitiveness.

## Root Cause Analysis
• **Root Cause:** The issue could be due to the same credit card that was previously declined for the AWS Service usage, as well as the project name assigned to the AWS account rather than the individual's name.
• **Lessons Learned:** Ensure that AWS accounts are created with team members who have not yet been involved in the account creation process. And AWS account name to be given an Individual’s name.

## Resolution and Mitigation
### Actions Taken to Resolve:
• **On March 10th, 2024,** one of our team members, [ Binupa ], was tasked with creating an AWS account using [ Aneesh ] credit card 
details.
• A new Gmail account was created using an individual name, without specifying a project name.
• The AWS account was created in the name of the credit card holder, with the correct address provided in this instance.
• **_So far, we have successfully created EC2 instances and have been able to access them._**

## Preventive Measures
### Recommendations:
• To prevent potential complications in future deployments, we have proposed a solution of creating AWS accounts in advance for team 
members who have not yet done so.
• This proactive measure will enable us to promptly address future requirements, avoid delayed deployments, and maintain customer satisfaction and confidence in our services.

## Conclusion
• Establishing AWS accounts in advance for team members who have yet to do so presents a proactive and preventive solution to potential complications in future deployments. By ensuring that all team members possess their AWS accounts, we aim to streamline the deployment process, reduce the likelihood of delayed deployments, and uphold our dedication to delivering consistent and reliable services to our customer. This proactive action demonstrates our 
commitment to maintaining customer satisfaction and confidence in our services while enhancing the efficiency and readiness of our deployment procedures
