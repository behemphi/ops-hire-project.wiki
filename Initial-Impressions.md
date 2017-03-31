This page is only intended to provide insight into my journey from the perspective of what I do (not) know or have experience with. Since David and I have worked together before, my hope is that he will gain some intuition on how to make the project better in terms of identifying the best candidate for Contrast.

---

I am not familiar with Ansible, the set up and operation of LDAP and server firewalls. This will be quite a bit of fun regardless, but I will have some trouble forming intelligent opinions.

I was surprised to find multiple machines in the system initially.  No big deal. I expected a single machine since Vagrant multi-machine is not a terribly well known/used feature.  You might consider that if you find candidates struggling there.

When I hit the syntax error on the first `vagrant up` I was taken aback for a moment. I inferred from the directions that I would have a working system. The specific phrase that informed this expectation is, "After the provisioning finishes, you will have a web application running locally..."

Fixing the above was pretty easy. I spent about 30 minutes reading the Ansible code and piecing together how it might work. As someone who knows Chef and has not worked with Ansible much before (1 week total, ~4 years ago), I realize that to do this right, I really need to learn Ansible itself.  This is a pretty big undertaking for an interview.  In other words, as an interviewee, I may say to myself, "Do I really want to invest my time in learning Ansible at the level I should to do this task, when clearly they can get someone more expert in the specific tool?"  So if you are looking for an Ansible expert, then this is great. If not necessarily an Ansible expert then I recommend making a "minimum viable effort" statement in the instructions.  

The `fail2ban` exercise seemed very easy and I was left wondering if there was something I was missing.  I took this to be an exercise that would have me show how to install something and use a template to lay down a configuration file. To that end I took the stock config and manipulated the max_retry and the CIDR. I wasn't sure how much farther to take this. In real life I would take software like this and parametrize every setting. I would then create a set of sane defaults (likely from the stock file) and set up a way to override them on a case by case basis. It looks like I can do this through the location of my attributes in the repo (defaults/main.yml vs vars/main.yml). 

I set out to use iptables, but I realized after 4 years I had forgotten everything. So, I decided to use UFW for this exercise. One thing I found disturbing about this is that the interaction with UFW through what amounts to the command line means that the rules are cumulative rather than idempotent. I suspect the best way to do this would be to directly manipulate the config files through a template.  Would love a chance to hear what you all are doing.

I started to hand craft an install of Nginx based on the apache stuff provided. In doing the research I ran in to `ansible-galaxy` and realized it resembled the Chef tool `berkshelf`. I am a big fan of the "berkshelf way" for cookbook development in Chef, so I decided to attempt the implementation this way. I hope this is not viewed as cheating. My goal is to demonstrate seeking the canonical way to solve a problem instead of simply coding it myself (i.e. use common patterns instead of NIH). I did the same with php-fpm.

I spent some time following up on the supposition that `ansible-galaxy` functioned like Chef `berkshelf` and could not find a way to treat the imported roles as configurable artifacts. So, I chose to import these galaxy roles directly into the project and operate on them there. I don't feel good about this because it would be impossible to upgrade the galaxy role once I start to hack it up. I hope to learn what I am missing.

