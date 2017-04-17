Adds some functions for running, validating and compiling Expression code, along with a new major mode that adds highlighting.

    ; expr compile, run osv.
    (defun expr () (interactive) (shell-command (concat "~/.expressions/expressions \"" buffer-file-name "\" ~/Desktop/expr.cpp")))
    (defun expr-run () (interactive) (shell-command (concat "~/.expressions/expressions \"" buffer-file-name "\" ~/Desktop/expr.cpp run-clean")))
    (defun expr-validate () (interactive) (shell-command (concat "~/.expressions/expressions \"" buffer-file-name "\" validate")))

    ; Expr major mode
    (setq expr-keywords '("define" "lambda" "type" "if" "switch" "AND" "OR" "let") )
    (setq expr-types '("Int" "Float" "String" "Char" "Bool"))
    (setq expr-constants '("true" "false" "null"))
    (setq expr-functions '("min" "max" "filter" "map" "print" "error" "append" "first" "last" "tail" "init" "ends" "list" "null" "length" "printLn" "writeFileContents" "getEnvironmentVariable" "even" "odd" "readFileContents"))

    (setq expr-keywords-regexp (regexp-opt expr-keywords 'words))
    (setq expr-type-regexp (regexp-opt expr-types 'words))
    (setq expr-constant-regexp (regexp-opt expr-constants 'words))
    (setq expr-functions-regexp (regexp-opt expr-functions 'words))

    (setq expr-font-lock-keywords
          `(
            (,expr-type-regexp . font-lock-type-face)
            (,expr-constant-regexp . font-lock-constant-face)
            (,expr-functions-regexp . font-lock-function-name-face)
            (,expr-keywords-regexp . font-lock-keyword-face)
            ))

    (define-derived-mode expr-mode c-mode "expr mode"
      "Major mode for editing Expressions code"
      (setq font-lock-defaults '((expr-font-lock-keywords)))
      (setq comment-start "#")
      (setq comment-end "")

      (modify-syntax-entry ?# "< b" expr-mode-syntax-table)
      (modify-syntax-entry ?\n "> b" expr-mode-syntax-table)
      )

    (setq expr-keywords nil)
    (setq expr-types nil)
    (setq expr-constants nil)
    (setq expr-functions nil)

    (setq expr-keywords-regexp nil)
    (setq expr-types-regexp nil)
    (setq expr-constants-regexp nil)
    (setq expr-functions-regexp nil)

    (provide 'expr-mode)

    ; Make .expr files open in expr-mode
    (add-to-list 'auto-mode-alist '("\\.expr\\'" . expr-mode))
