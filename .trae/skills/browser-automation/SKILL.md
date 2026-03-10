---
name: "browser-automation"
description: "Automates browser operations with configurable actions. Invoke when user needs web scraping, form filling, UI testing, or automated browser interactions."
---

# Browser Automation Skill

This skill provides comprehensive browser automation capabilities with configurable action sequences for OpenClaw.

## Overview

Browser Automation Skill enables automated browser operations including:
- Web page navigation and interaction
- Form filling and submission
- Element selection and manipulation
- Screenshot capture
- Data extraction
- Multi-step workflow automation

## When to Invoke

Invoke this skill when:
- User requests web scraping or data extraction
- User needs automated form filling
- User wants to perform UI testing
- User requires automated browser workflows
- User asks about browser automation configuration

## Configuration

Actions are configured via YAML or JSON format. Each action defines:
- `type`: Action type (navigate, click, type, wait, screenshot, extract, etc.)
- `selector`: CSS selector or XPath for target element
- `value`: Value to input or parameter
- `options`: Additional configuration options

## Supported Actions

### Navigation Actions
- `navigate`: Navigate to URL
- `back`: Go back in history
- `forward`: Go forward in history
- `refresh`: Refresh current page

### Interaction Actions
- `click`: Click on element
- `type`: Type text into input field
- `select`: Select option from dropdown
- `hover`: Hover over element
- `scroll`: Scroll page or element

### Wait Actions
- `wait`: Wait for specified time
- `wait_for_selector`: Wait for element to appear
- `wait_for_navigation`: Wait for page navigation

### Data Actions
- `extract`: Extract data from page
- `screenshot`: Capture screenshot
- `pdf`: Generate PDF

### Advanced Actions
- `execute_script`: Execute JavaScript
- `evaluate`: Evaluate JavaScript expression
- `frame`: Switch to iframe

## Configuration Schema

```yaml
actions:
  - type: navigate
    url: "https://example.com"
    
  - type: wait_for_selector
    selector: "#username"
    
  - type: type
    selector: "#username"
    value: "user@example.com"
    
  - type: type
    selector: "#password"
    value: "${PASSWORD}"
    
  - type: click
    selector: "button[type=submit]"
    
  - type: wait_for_navigation
    
  - type: screenshot
    filename: "result.png"
```

## Variables

Support environment variable substitution:
- `${VAR_NAME}`: Environment variable
- `{{config.key}}`: Configuration value

## Error Handling

Each action supports:
- `retry`: Number of retry attempts
- `timeout`: Maximum wait time
- `on_error`: Error handling strategy (continue, stop, skip)

## Usage Examples

### Example 1: Login Automation
```yaml
actions:
  - type: navigate
    url: "https://app.example.com/login"
  - type: type
    selector: "input[name=email]"
    value: "${LOGIN_EMAIL}"
  - type: type
    selector: "input[name=password]"
    value: "${LOGIN_PASSWORD}"
  - type: click
    selector: "button.login"
  - type: wait_for_navigation
```

### Example 2: Data Extraction
```yaml
actions:
  - type: navigate
    url: "https://news.example.com"
  - type: wait_for_selector
    selector: ".article-list"
  - type: extract
    selector: ".article"
    multiple: true
    fields:
      title: "h2"
      link: "a@href"
      date: ".date"
```

### Example 3: Form Submission
```yaml
actions:
  - type: navigate
    url: "https://forms.example.com"
  - type: type
    selector: "#name"
    value: "John Doe"
  - type: select
    selector: "#country"
    value: "US"
  - type: click
    selector: "#terms-checkbox"
  - type: click
    selector: "button[type=submit]"
```

## Implementation Notes

1. Use Playwright or Puppeteer as the browser automation engine
2. Support both headless and headed modes
3. Implement action chaining with proper error handling
4. Provide detailed logging for debugging
5. Support parallel execution for independent actions

## Output

The skill returns:
- Execution status (success/failure)
- Extracted data (if applicable)
- Screenshots (if captured)
- Execution logs
- Error messages (if any)
