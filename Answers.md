The “Why”: In your own words, what is the single most important business reason for a software team to adopt a CI/CD pipeline? Move beyond technical jargon and focus on the impact on the team and the product.
The “How”: Describe the difference between Continuous Integration and Continuous Deployment. At what point in the process does one end and the other begin?
Tool Comparison: Based on the article, which CI/CD tool (GitHub Actions, GitLab CI, or Jenkins) would you recommend for a small, budget-conscious startup that already uses GitHub for its code? Justify your choice with at least two specific reasons from the article.
Flexibility vs. Simplicity: The article describes Jenkins as highly flexible and customizable, while GitHub Actions is praised for its simplicity and integration. Describe a scenario where the flexibility of Jenkins would be a significant advantage over GitHub Actions, even with the higher maintenance cost.
Personal Connection: Think about a project you have worked on (personal, academic, or professional). Describe one specific, manual step in your development or deployment process that could have been automated and improved by a CI/CD pipeline.

1. The single most important business reason to switch to a CI/CD pipeline is speed. Developers, and by proxy companies, work quicker with CI/CD. Both in development and fixing bugs this creates a better experience for the users and in turn makes the company more profitable. 

2. Continuous Intergration is always happening as new code is pushed up to the shared repos, its basically always checking if the new code works and doesnt cause any problems. Continous Deployment starts right after that ends and is constantly pushing the new validated code out into the actual website/program without needing manual human approval which lets those fixes go out quickly. 

3. I think Github Actions is the best for a smaller company because it works natively inside Github and it has a low maintenence and setup costs which is perfect for a company with not that much capital and not that many hands to do work. 

4. Jenkins would be really good for a team that needs a fully customizable pipeline that they can use for specific things. A good example is integrating with older applications. 

5. When we did the api project that required us to actually host a real website using an api (i did the countries api) it wouldve been nice to be able to use the CI/CD to see changes in real time instead of unpublishing the site, fixing issues and then republishing to see if the changes worked. 