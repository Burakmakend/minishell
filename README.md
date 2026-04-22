*This project has been created as part of the 42 curriculum by ycakmakc, burozdem*

# Minishell

## Overview
This project is a simple implementation of a UNIX shell, built as part of the 42 curriculum. It explores the depths of process creation, file descriptor manipulation, abstract syntax trees (AST) for parsing, and advanced signal handling.

## AI Usage Statement
During the development, debugging, and refactoring of this project, Artificial Intelligence (LLMs) was utilized strictly as an educational tutor and architectural reviewer:
- **Bash Replication:** Used to understand the exact edge cases of original Bash behaviors (e.g., how `export` handles null strings, or how `cd` manages paths).
- **Signal & FD Management:** Used to architect the `dup`/`dup2` strategy for breaking `readline` during heredoc inputs without violating external function restrictions.
- **Norminette Compliance:** Used to refactor complex parsing and expansion functions to adhere strictly to the 42 Norm (25 lines, 5 functions max) while maintaining algorithm efficiency.
- **Makefile Optimization:** Used to correctly dynamically link the custom `libft` library according to the subject's compilation rules.