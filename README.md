This is a simple project to hijack DNS resolves in Java by java agent.
The purpose for this project is to manually set IP address for some DNS Hosts in Java.

For me, the use case is:
- I need to resolve a private host (like abc.com) to IP (1.2.3.4)
- I do not have permission to edit /etc/hosts on my laptop (It is company managed).

With this small project I can do it.

Most of the code are from netfilter project (https://gitee.com/ja-netfilter/ja-netfilter). I only made small changes.
Thank you to all contributors for original project!
