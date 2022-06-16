# ESlint
```json
{
  "env": {
    "browser": true,
    "es2021": true
  },
  "extends": ["naver", "prettier"],
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": "latest",
    "sourceType": "module"
  },
  "rules": {},
  "root": true
}
```

# Prettier
```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "htmlWhitespaceSensitivity": "css",
  "jsxSingleQuote": false,
  "printWidth": 80,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "endOfLine": "lf",
  "semi": true,
  "useTabs": false
}
```
# Naming Convention

**변수, 함수 : camelCase**

**컴포넌트, 파일 : PascalCase**

**상수 : UPPERCASE_SNAKE_CASE**

**폴더 : kebab-case**