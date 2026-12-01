# DESIGN_SYSTEM.md — Design System Specification
## WebServicers Platform — Unified Component Library & Tokens

---

## 1. Design Tokens (CSS Custom Properties)

### 1.1 Core Color Palette

```css
/* File: src/app/globals.css */
:root {
  /* === BRAND COLORS === */
  --color-primary: #5b62d4;
  --color-primary-hover: #4a50c4;
  --color-primary-light: #eee6fe;
  --color-primary-text: #ffffff;
  
  --color-accent: #85ecce;
  --color-accent-hover: #6de0c0;
  --color-accent-light: #e6fbf3;
  --color-accent-text: #0a3d2e;
  
  /* === NEUTRAL COLORS === */
  --color-dark: #181c1f;
  --color-dark-hover: #2b2f32;
  --color-text-primary: #14232b;
  --color-text-secondary: #535862;
  --color-text-muted: #8b919a;
  --color-text-inverse: #ffffff;
  
  --color-white: #ffffff;
  --color-surface: #fcfbf7;
  --color-surface-hover: #f7f7f9;
  --color-border: #ddd3c5;
  --color-border-strong: #c4bdb0;
  --color-border-focus: var(--color-primary);
  
  /* === ENTERPRISE DARK SECTION === */
  --color-enterprise-bg: #0a091c;
  --color-enterprise-surface: #121028;
  --color-enterprise-border: #ffffff1a;
  --color-enterprise-text: #ffffff;
  --color-enterprise-muted: #ffffffb3;
  --color-enterprise-accent: #bec2ff;
  
  /* === SEMANTIC COLORS === */
  --color-success: #10b981;
  --color-success-light: #d1fae5;
  --color-success-text: #065f46;
  
  --color-warning: #f59e0b;
  --color-warning-light: #fef3c7;
  --color-warning-text: #92400e;
  
  --color-error: #ef4444;
  --color-error-light: #fee2e2;
  --color-error-text: #991b1b;
  
  --color-info: #3b82f6;
  --color-info-light: #dbeafe;
  --color-info-text: #1e40af;
  
  /* === OVERLAY === */
  --overlay-backdrop: #00000073; /* 45% */
  --overlay-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.25);
}
```

### 1.2 Dark Mode Overrides

```css
[data-theme="dark"] {
  --color-white: #0f1115;
  --color-surface: #181c1f;
  --color-surface-hover: #1f2630;
  --color-border: #2d3540;
  --color-border-strong: #3d4858;
  --color-text-primary: #f1f5f9;
  --color-text-secondary: #94a3b8;
  --color-text-muted: #64748b;
  --color-primary-light: #3b3f8a;
  --color-accent-light: #0a3d2e;
  --color-success-light: #064e3b;
  --color-warning-light: #78350f;
  --color-error-light: #7f1d1d;
  --color-info-light: #1e3a5f;
  --admin-sidebar-bg: #111418;
  --portal-sidebar-bg: #111418;
  --table-header-bg: #181c1f;
  --table-row-hover: #1f2630;
}
```

### 1.3 Typography Scale

```css
:root {
  /* Font Families */
  --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono: 'Spline Sans Mono', 'JetBrains Mono', 'Fira Code', monospace;
  
  /* Display / Headlines */
  --text-display: clamp(2.5rem, 5vw, 4.25rem) / 1.1;      /* 40-68px */
  --text-h1: clamp(2rem, 4vw, 3rem) / 1.2;                 /* 32-48px */
  --text-h2: clamp(1.5rem, 3vw, 2.25rem) / 1.3;            /* 24-36px */
  --text-h3: clamp(1.25rem, 2.5vw, 1.75rem) / 1.4;         /* 20-28px */
  --text-h4: clamp(1.125rem, 2vw, 1.5rem) / 1.4;           /* 18-24px */
  
  /* Body Text */
  --text-lg: 1.125rem / 1.7;    /* 18px */
  --text-base: 1rem / 1.6;      /* 16px */
  --text-sm: 0.875rem / 1.5;    /* 14px */
  --text-xs: 0.75rem / 1.5;     /* 12px */
  --text-mono-xs: 0.6875rem / 1.5;  /* 11px */
  --text-mono-label: 0.625rem / 1.5; /* 10px */
  
  /* Font Weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  
  /* Letter Spacing */
  --tracking-tight: -0.02em;
  --tracking-normal: 0;
  --tracking-wide: 0.02em;
  --tracking-wider: 0.1em;  /* For mono labels */
}
```

### 1.4 Spacing System

```css
:root {
  --space-0: 0;
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-7: 1.75rem;   /* 28px */
  --space-8: 2rem;      /* 32px */
  --space-9: 2.25rem;   /* 36px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-14: 3.5rem;   /* 56px */
  --space-16: 4rem;     /* 64px */
  --space-20: 5rem;     /* 80px */
  --space-24: 6rem;     /* 96px */
}
```

### 1.5 Border Radius

```css
:root {
  --radius-none: 0;
  --radius-sm: 0.375rem;    /* 6px */
  --radius-md: 0.5rem;      /* 8px */
  --radius-lg: 0.75rem;     /* 12px */
  --radius-xl: 1rem;        /* 16px */
  --radius-2xl: 1.5rem;     /* 24px */
  --radius-3xl: 2rem;       /* 32px */
  --radius-full: 9999px;    /* Pill */
}
```

### 1.6 Shadows

```css
:root {
  --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
  --shadow-overlay: var(--overlay-shadow);
}
```

### 1.7 Transitions

```css
:root {
  --transition-fast: 100ms ease-out;
  --transition-base: 150ms ease-out;
  --transition-slow: 300ms ease-out;
  --transition-slower: 500ms ease-out;
}
```

### 1.8 Z-Index Scale

```css
:root {
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 300;
  --z-modal-backdrop: 400;
  --z-modal: 500;
  --z-popover: 600;
  --z-tooltip: 700;
  --z-toast: 800;
}
```

### 1.9 Layout Dimensions

```css
:root {
  --sidebar-width: 260px;
  --sidebar-collapsed-width: 72px;
  --topbar-height: 64px;
  --portal-topbar-height: 60px;
  --content-max-marketing: 1368px;
  --content-max-admin: 1160px;
  --content-max-portal: 1140px;
}
```

---

## 2. Tailwind CSS Configuration

```javascript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: 'class',
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: 'var(--color-primary)',
          hover: 'var(--color-primary-hover)',
          light: 'var(--color-primary-light)',
          text: 'var(--color-primary-text)',
        },
        accent: {
          DEFAULT: 'var(--color-accent)',
          hover: 'var(--color-accent-hover)',
          light: 'var(--color-accent-light)',
          text: 'var(--color-accent-text)',
        },
        dark: {
          DEFAULT: 'var(--color-dark)',
          hover: 'var(--color-dark-hover)',
        },
        text: {
          primary: 'var(--color-text-primary)',
          secondary: 'var(--color-text-secondary)',
          muted: 'var(--color-text-muted)',
          inverse: 'var(--color-text-inverse)',
        },
        surface: {
          DEFAULT: 'var(--color-surface)',
          hover: 'var(--color-surface-hover)',
        },
        border: {
          DEFAULT: 'var(--color-border)',
          strong: 'var(--color-border-strong)',
          focus: 'var(--color-border-focus)',
        },
        enterprise: {
          bg: 'var(--color-enterprise-bg)',
          surface: 'var(--color-enterprise-surface)',
          border: 'var(--color-enterprise-border)',
          text: 'var(--color-enterprise-text)',
          muted: 'var(--color-enterprise-muted)',
          accent: 'var(--color-enterprise-accent)',
        },
        success: {
          DEFAULT: 'var(--color-success)',
          light: 'var(--color-success-light)',
          text: 'var(--color-success-text)',
        },
        warning: {
          DEFAULT: 'var(--color-warning)',
          light: 'var(--color-warning-light)',
          text: 'var(--color-warning-text)',
        },
        error: {
          DEFAULT: 'var(--color-error)',
          light: 'var(--color-error-light)',
          text: 'var(--color-error-text)',
        },
        info: {
          DEFAULT: 'var(--color-info)',
          light: 'var(--color-info-light)',
          text: 'var(--color-info-text)',
        },
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        mono: ['var(--font-mono)'],
      },
      fontSize: {
        display: ['var(--text-display)', { fontWeight: '700', letterSpacing: 'var(--tracking-tight)' }],
        h1: ['var(--text-h1)', { fontWeight: '700', letterSpacing: 'var(--tracking-tight)' }],
        h2: ['var(--text-h2)', { fontWeight: '700', letterSpacing: 'var(--tracking-tight)' }],
        h3: ['var(--text-h3)', { fontWeight: '700', letterSpacing: 'var(--tracking-tight)' }],
        h4: ['var(--text-h4)', { fontWeight: '600' }],
        lg: ['var(--text-lg)', { lineHeight: '1.7' }],
        base: ['var(--text-base)', { lineHeight: '1.6' }],
        sm: ['var(--text-sm)', { lineHeight: '1.5' }],
        xs: ['var(--text-xs)', { lineHeight: '1.5' }],
        'mono-xs': ['var(--text-mono-xs)', { lineHeight: '1.5', fontFamily: 'var(--font-mono)' }],
        'mono-label': ['var(--text-mono-label)', { lineHeight: '1.5', fontFamily: 'var(--font-mono)', fontWeight: '600', letterSpacing: 'var(--tracking-wider)', textTransform: 'uppercase' }],
      },
      spacing: {
        0: 'var(--space-0)',
        1: 'var(--space-1)',
        2: 'var(--space-2)',
        3: 'var(--space-3)',
        4: 'var(--space-4)',
        5: 'var(--space-5)',
        6: 'var(--space-6)',
        7: 'var(--space-7)',
        8: 'var(--space-8)',
        9: 'var(--space-9)',
        10: 'var(--space-10)',
        12: 'var(--space-12)',
        14: 'var(--space-14)',
        16: 'var(--space-16)',
        20: 'var(--space-20)',
        24: 'var(--space-24)',
      },
      borderRadius: {
        none: 'var(--radius-none)',
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
        '2xl': 'var(--radius-2xl)',
        '3xl': 'var(--radius-3xl)',
        full: 'var(--radius-full)',
      },
      boxShadow: {
        xs: 'var(--shadow-xs)',
        sm: 'var(--shadow-sm)',
        DEFAULT: 'var(--shadow-md)',
        md: 'var(--shadow-md)',
        lg: 'var(--shadow-lg)',
        xl: 'var(--shadow-xl)',
        overlay: 'var(--shadow-overlay)',
      },
      transitionDuration: {
        fast: '100ms',
        base: '150ms',
        slow: '300ms',
        slower: '500ms',
      },
      transitionTimingFunction: {
        DEFAULT: 'ease-out',
      },
      zIndex: {
        dropdown: '100',
        sticky: '200',
        fixed: '300',
        'modal-backdrop': '400',
        modal: '500',
        popover: '600',
        tooltip: '700',
        toast: '800',
      },
      maxWidth: {
        marketing: 'var(--content-max-marketing)',
        admin: 'var(--content-max-admin)',
        portal: 'var(--content-max-portal)',
      },
    },
  },
  plugins: [],
};

export default config;
```

---

## 3. Base Components

### 3.1 Button (`src/components/ui/Button.tsx`)

```tsx
import { ButtonHTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'outline' | 'ghost' | 'danger';
  size?: 'xs' | 'sm' | 'base' | 'lg';
  loading?: boolean;
  iconLeft?: React.ReactNode;
  iconRight?: React.ReactNode;
  fullWidth?: boolean;
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant = 'primary', size = 'base', loading, iconLeft, iconRight, fullWidth, disabled, children, ...props }, ref) => {
    const baseStyles = 'inline-flex items-center justify-center font-semibold rounded-full transition-all duration-fast focus:outline-none focus:ring-2 focus:ring-primary focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed';
    
    const variants = {
      primary: 'bg-dark text-white hover:bg-dark-hover shadow-xs active:scale-[0.98]',
      outline: 'border border-border bg-white text-text-primary hover:bg-surface-hover active:scale-[0.98]',
      ghost: 'bg-transparent text-text-primary hover:bg-surface-hover active:scale-[0.98]',
      danger: 'bg-error text-white hover:bg-error/90 shadow-xs active:scale-[0.98]',
    };
    
    const sizes = {
      xs: 'h-8 px-3 text-mono-xs gap-1.5',
      sm: 'h-10 px-4 text-sm gap-2',
      base: 'h-12 px-6 text-base gap-2',
      lg: 'h-14 px-8 text-lg gap-2',
    };
    
    return (
      <button
        ref={ref}
        className={cn(baseStyles, variants[variant], sizes[size], fullWidth && 'w-full', className)}
        disabled={disabled || loading}
        {...props}
      >
        {loading ? (
          <svg className="animate-spin h-4 w-4" viewBox="0 0 24 24">
            <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="3" fill="none" />
            <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" />
          </svg>
        ) : (
          <>
            {iconLeft && <span className="flex-shrink-0">{iconLeft}</span>}
            {children}
            {iconRight && <span className="flex-shrink-0">{iconRight}</span>}
          </>
        )}
      </button>
    );
  }
);

Button.displayName = 'Button';
```

### 3.2 Input (`src/components/ui/Input.tsx`)

```tsx
import { InputHTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  hint?: string;
  iconLeft?: React.ReactNode;
  iconRight?: React.ReactNode;
}

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ className, label, error, hint, iconLeft, iconRight, id, ...props }, ref) => {
    const inputId = id || label?.toLowerCase().replace(/\s+/g, '-');
    
    return (
      <div className="w-full">
        {label && (
          <label htmlFor={inputId} className="block text-sm font-medium text-text-primary mb-1.5">
            {label}
          </label>
        )}
        <div className="relative">
          {iconLeft && (
            <div className="absolute left-3 top-1/2 -translate-y-1/2 text-text-muted pointer-events-none">
              {iconLeft}
            </div>
          )}
          <input
            ref={ref}
            id={inputId}
            className={cn(
              'w-full rounded-lg border bg-white text-text-primary placeholder-text-muted',
              'transition-colors duration-fast',
              'focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent',
              'disabled:bg-surface disabled:cursor-not-allowed',
              iconLeft && 'pl-10',
              iconRight && 'pr-10',
              error && 'border-error focus:ring-error',
              !error && 'border-border hover:border-border-strong',
              className
            )}
            aria-invalid={error ? 'true' : 'false'}
            aria-describedby={error ? `${inputId}-error` : hint ? `${inputId}-hint` : undefined}
            {...props}
          />
          {iconRight && (
            <div className="absolute right-3 top-1/2 -translate-y-1/2 text-text-muted pointer-events-none">
              {iconRight}
            </div>
          )}
        </div>
        {error && (
          <p id={`${inputId}-error`} className="mt-1.5 text-xs text-error" role="alert">
            {error}
          </p>
        )}
        {hint && !error && (
          <p id={`${inputId}-hint`} className="mt-1.5 text-xs text-text-muted">
            {hint}
          </p>
        )}
      </div>
    );
  }
);

Input.displayName = 'Input';
```

### 3.3 Card (`src/components/ui/Card.tsx`)

```tsx
import { HTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface CardProps extends HTMLAttributes<HTMLDivElement> {
  variant?: 'default' | 'surface' | 'enterprise';
  padding?: 'none' | 'sm' | 'base' | 'lg';
  hover?: boolean;
}

export const Card = forwardRef<HTMLDivElement, CardProps>(
  ({ className, variant = 'default', padding = 'base', hover, children, ...props }, ref) => {
    const variants = {
      default: 'bg-white border border-border',
      surface: 'bg-surface border border-border/60',
      enterprise: 'bg-enterprise-bg border border-enterprise-border text-enterprise-text',
    };
    
    const paddings = {
      none: '',
      sm: 'p-4',
      base: 'p-6',
      lg: 'p-8',
    };
    
    const hoverStyles = hover 
      ? 'transition-all duration-base hover:shadow-md hover:-translate-y-0.5 cursor-pointer' 
      : '';
    
    return (
      <div
        ref={ref}
        className={cn(
          'rounded-2xl',
          variants[variant],
          paddings[padding],
          hoverStyles,
          className
        )}
        {...props}
      >
        {children}
      </div>
    );
  }
);

Card.displayName = 'Card';
```

### 3.4 Badge (`src/components/ui/Badge.tsx`)

```tsx
import { HTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface BadgeProps extends HTMLAttributes<HTMLSpanElement> {
  variant?: 'default' | 'success' | 'warning' | 'error' | 'info' | 'primary' | 'accent';
  size?: 'xs' | 'sm' | 'base';
  dot?: boolean;
}

export const Badge = forwardRef<HTMLSpanElement, BadgeProps>(
  ({ className, variant = 'default', size = 'base', dot, children, ...props }, ref) => {
    const variants = {
      default: 'bg-border text-text-secondary',
      success: 'bg-success-light text-success-text',
      warning: 'bg-warning-light text-warning-text',
      error: 'bg-error-light text-error-text',
      info: 'bg-info-light text-info-text',
      primary: 'bg-primary-light text-primary',
      accent: 'bg-accent-light text-accent-text',
    };
    
    const sizes = {
      xs: 'px-2 py-0.5 text-mono-xs gap-1',
      sm: 'px-2.5 py-1 text-xs gap-1.5',
      base: 'px-3 py-1 text-sm gap-1.5',
    };
    
    return (
      <span
        ref={ref}
        className={cn(
          'inline-flex items-center font-semibold rounded-full',
          variants[variant],
          sizes[size],
          className
        )}
        {...props}
      >
        {dot && <span className="h-1.5 w-1.5 rounded-full bg-current opacity-60" />}
        {children}
      </span>
    );
  }
);

Badge.displayName = 'Badge';
```

### 3.5 Table (`src/components/ui/DataTable.tsx`)

```tsx
import { TableHTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';
import { ChevronUp, ChevronDown } from 'lucide-react';

interface Column<T> {
  key: string;
  header: string;
  render?: (row: T) => React.ReactNode;
  className?: string;
  sortable?: boolean;
}

interface DataTableProps<T> extends TableHTMLAttributes<HTMLTableElement> {
  columns: Column<T>[];
  data: T[];
  keyExtractor: (row: T) => string;
  sortBy?: string;
  sortOrder?: 'asc' | 'desc';
  onSort?: (key: string, order: 'asc' | 'desc') => void;
  striped?: boolean;
  hoverable?: boolean;
  emptyMessage?: string;
}

export function DataTable<T>({
  columns,
  data,
  keyExtractor,
  sortBy,
  sortOrder,
  onSort,
  striped = true,
  hoverable = true,
  emptyMessage = 'No data available',
  className,
  children,
  ...props
}: DataTableProps<T>) {
  return (
    <div className="overflow-x-auto rounded-xl border border-border">
      <table className={cn('w-full text-sm', className)} {...props}>
        <thead className="bg-surface border-b border-border">
          <tr>
            {columns.map((col) => (
              <th
                key={col.key}
                className={cn(
                  'px-4 py-3 text-left font-semibold text-text-secondary',
                  'text-mono-xs uppercase tracking-wider',
                  col.sortable && 'cursor-pointer select-none hover:text-text-primary',
                  col.className
                )}
                onClick={col.sortable && onSort ? () => onSort(col.key, sortBy === col.key && sortOrder === 'asc' ? 'desc' : 'asc') : undefined}
              >
                <div className="flex items-center gap-1.5">
                  {col.header}
                  {col.sortable && sortBy === col.key && (
                    sortOrder === 'asc' ? <ChevronUp className="h-3.5 w-3.5" /> : <ChevronDown className="h-3.5 w-3.5" />
                  )}
                </div>
              </th>
            ))}
          </tr>
        </thead>
        <tbody className="divide-y divide-border">
          {data.length === 0 ? (
            <tr>
              <td colSpan={columns.length} className="px-4 py-12 text-center text-text-muted">
                {emptyMessage}
              </td>
            </tr>
          ) : (
            data.map((row, rowIndex) => (
              <tr
                key={keyExtractor(row)}
                className={cn(
                  'transition-colors duration-fast',
                  striped && rowIndex % 2 === 1 && 'bg-surface/50',
                  hoverable && 'hover:bg-surface-hover'
                )}
              >
                {columns.map((col) => (
                  <td key={col.key} className={cn('px-4 py-3 text-text-primary', col.className)}>
                    {col.render ? col.render(row) : (row as Record<string, unknown>)[col.key]?.toString() ?? '—'}
                  </td>
                ))}
              </tr>
            ))
          )}
        </tbody>
      </table>
    </div>
  );
}
```

### 3.6 Modal (`src/components/ui/Modal.tsx`)

```tsx
import { Fragment, ReactNode, useEffect } from 'react';
import { X } from 'lucide-react';
import { cn } from '@/lib/utils';
import { Portal } from './Portal';

interface ModalProps {
  open: boolean;
  onClose: () => void;
  title?: string;
  description?: string;
  children: ReactNode;
  size?: 'sm' | 'base' | 'lg' | 'xl' | 'full';
  showClose?: boolean;
}

const sizes = {
  sm: 'max-w-sm',
  base: 'max-w-lg',
  lg: 'max-w-2xl',
  xl: 'max-w-4xl',
  full: 'max-w-[90vw]',
};

export function Modal({ open, onClose, title, description, children, size = 'base', showClose = true }: ModalProps) {
  useEffect(() => {
    if (open) {
      document.body.style.overflow = 'hidden';
      return () => { document.body.style.overflow = ''; };
    }
  }, [open]);
  
  if (!open) return null;
  
  return (
    <Portal>
      <div className="fixed inset-0 z-[500] flex items-center justify-center p-4" role="dialog" aria-modal="true" aria-labelledby={title ? 'modal-title' : undefined} aria-describedby={description ? 'modal-description' : undefined}>
        <div 
          className="fixed inset-0 bg-black/45 backdrop-blur-sm transition-opacity" 
          onClick={onClose}
          aria-hidden="true"
        />
        <div
          className={cn(
            'relative z-10 w-full bg-white rounded-2xl shadow-overlay',
            'animate-in fade-in zoom-in-95 duration-base',
            sizes[size]
          )}
          onClick={(e) => e.stopPropagation()}
        >
          {(title || showClose) && (
            <div className="flex items-start justify-between gap-4 px-6 py-4 border-b border-border">
              <div>
                {title && (
                  <h2 id="modal-title" className="text-h4 font-semibold text-text-primary">
                    {title}
                  </h2>
                )}
                {description && (
                  <p id="modal-description" className="mt-1 text-sm text-text-secondary">
                    {description}
                  </p>
                )}
              </div>
              {showClose && (
                <button
                  type="button"
                  onClick={onClose}
                  className="flex-shrink-0 w-8 h-8 rounded-lg text-text-muted hover:text-text-primary hover:bg-surface transition-colors duration-fast flex items-center justify-center"
                  aria-label="Close modal"
                >
                  <X className="h-4 w-4" />
                </button>
              )}
            </div>
          )}
          <div className="p-6">
            {children}
          </div>
        </div>
      </div>
    </Portal>
  );
}
```

### 3.7 Portal (`src/components/ui/Portal.tsx`)

```tsx
import { useEffect, useRef, useState } from 'react';
import { createPortal } from 'react-dom';

interface PortalProps {
  children: React.ReactNode;
  containerId?: string;
}

export function Portal({ children, containerId = 'portal-root' }: PortalProps) {
  const [mounted, setMounted] = useState(false);
  const containerRef = useRef<HTMLDivElement | null>(null);
  
  useEffect(() => {
    setMounted(true);
    let container = document.getElementById(containerId);
    if (!container) {
      container = document.createElement('div');
      container.id = containerId;
      document.body.appendChild(container);
    }
    containerRef.current = container;
    return () => {
      if (container && container.children.length === 0) {
        container.remove();
      }
    };
  }, [containerId]);
  
  if (!mounted || !containerRef.current) return null;
  
  return createPortal(children, containerRef.current);
}
```

### 3.8 Dropdown (`src/components/ui/Dropdown.tsx`)

```tsx
import { Fragment, ReactNode, useRef, useState, useEffect } from 'react';
import { ChevronDown, ChevronUp } from 'lucide-react';
import { Portal } from './Portal';
import { cn } from '@/lib/utils';

interface DropdownItem {
  label: string;
  onClick: () => void;
  icon?: ReactNode;
  disabled?: boolean;
  danger?: boolean;
  divider?: boolean;
}

interface DropdownProps {
  trigger: ReactNode;
  items: DropdownItem[];
  align?: 'left' | 'right';
  offset?: number;
}

export function Dropdown({ trigger, items, align = 'left', offset = 4 }: DropdownProps) {
  const [open, setOpen] = useState(false);
  const triggerRef = useRef<HTMLButtonElement>(null);
  const contentRef = useRef<HTMLDivElement>(null);
  
  useEffect(() => {
    function handleClickOutside(event: MouseEvent) {
      if (triggerRef.current?.contains(event.target as Node)) return;
      if (contentRef.current?.contains(event.target as Node)) return;
      setOpen(false);
    }
    
    if (open) {
      document.addEventListener('mousedown', handleClickOutside);
    }
    return () => document.removeEventListener('mousedown', handleClickOutside);
  }, [open]);
  
  return (
    <Fragment>
      <div ref={triggerRef} className="relative inline-block">
        {typeof trigger === 'object' && 'props' in trigger && (trigger as React.ReactElement).props?.onClick 
          ? trigger 
          : <button onClick={() => setOpen(!open)} className="relative">{trigger}</button>
        }
      </div>
      
      <Portal>
        {open && (
          <div
            ref={contentRef}
            className={cn(
              'fixed z-[600] mt-2 min-w-[180px] bg-white rounded-xl border border-border shadow-overlay',
              'animate-in fade-in-0 zoom-in-95 duration-fast',
              align === 'right' ? 'right-0' : 'left-0'
            )}
            style={{ transformOrigin: align === 'right' ? 'top right' : 'top left' }}
          >
            <div className="py-1.5">
              {items.map((item, index) => (
                <Fragment key={index}>
                  {item.divider && index > 0 && <div className="border-t border-border my-1.5" />}
                  {!item.divider && (
                    <button
                      type="button"
                      onClick={() => { item.onClick(); setOpen(false); }}
                      disabled={item.disabled}
                      className={cn(
                        'w-full px-3 py-2 text-sm text-left transition-colors duration-fast',
                        'flex items-center gap-2',
                        item.danger ? 'text-error hover:bg-error-light' : 'text-text-primary hover:bg-surface-hover',
                        item.disabled && 'opacity-50 cursor-not-allowed'
                      )}
                    >
                      {item.icon && <span className="flex-shrink-0 h-4 w-4">{item.icon}</span>}
                      {item.label}
                    </button>
                  )}
                </Fragment>
              ))}
            </div>
          </div>
        )}
      </Portal>
    </Fragment>
  );
}
```

### 3.9 Tabs (`src/components/ui/Tabs.tsx`)

```tsx
import { ButtonHTMLAttributes, forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface TabsProps {
  items: { label: string; value: string; disabled?: boolean }[];
  value: string;
  onChange: (value: string) => void;
  variant?: 'pills' | 'underline' | 'segmented';
  className?: string;
}

export function Tabs({ items, value, onChange, variant = 'pills', className }: TabsProps) {
  const variants = {
    pills: 'inline-flex items-center gap-1 p-1 bg-surface rounded-full',
    underline: 'flex items-center gap-6 border-b border-border',
    segmented: 'inline-flex items-center gap-0 p-1 bg-surface rounded-lg',
  };
  
  const itemVariants = {
    pills: (active: boolean) => cn(
      'px-4 py-2 text-sm font-semibold rounded-full transition-all duration-fast',
      active ? 'bg-white text-text-primary shadow-xs' : 'text-text-secondary hover:text-text-primary'
    ),
    underline: (active: boolean) => cn(
      'pb-3 text-sm font-semibold border-b-2 transition-all duration-fast',
      active ? 'border-primary text-text-primary' : 'border-transparent text-text-secondary hover:text-text-primary'
    ),
    segmented: (active: boolean) => cn(
      'px-4 py-2 text-sm font-semibold rounded-md transition-all duration-fast',
      active ? 'bg-white text-text-primary shadow-xs' : 'text-text-secondary hover:text-text-primary'
    ),
  };
  
  return (
    <div className={cn(variants[variant], className)} role="tablist">
      {items.map((item) => (
        <button
          key={item.value}
          role="tab"
          aria-selected={value === item.value}
          aria-controls={`panel-${item.value}`}
          id={`tab-${item.value}`}
          onClick={() => !item.disabled && onChange(item.value)}
          disabled={item.disabled}
          className={cn(itemVariants[variant](value === item.value), item.disabled && 'opacity-50 cursor-not-allowed')}
        >
          {item.label}
        </button>
      ))}
    </div>
  );
}
```

---

## 4. Layout Shells

### 4.1 MarketingShell (`src/components/shell/MarketingShell.tsx`)

```tsx
import { ReactNode } from 'react';
import { Navbar } from '@/components/marketing/Navbar';
import { Footer } from '@/components/marketing/Footer';

interface MarketingShellProps {
  children: ReactNode;
}

export function MarketingShell({ children }: MarketingShellProps) {
  return (
    <div className="flex min-h-screen flex-col bg-white">
      <Navbar />
      <main className="flex-1">{children}</main>
      <Footer />
    </div>
  );
}
```

### 4.2 PortalShell (`src/components/shell/PortalShell.tsx`)

```tsx
'use client';

import { ReactNode, useState } from 'react';
import { Sidebar } from './Sidebar';
import { Topbar } from './Topbar';
import { CreateProjectModal } from '@/components/ui/CreateProjectModal';
import { useDashboard } from '@/context/DashboardContext';
import { X } from 'lucide-react';

interface PortalShellProps {
  children: ReactNode;
}

export function PortalShell({ children }: PortalShellProps) {
  const { mobileMenuOpen, setMobileMenuOpen } = useDashboard();
  
  return (
    <div className="app-shell--workspace">
      <Sidebar />
      <Topbar />
      
      <main className="shell-content-surface">
        <div className="max-w-[1140px] mx-auto w-full">{children}</div>
      </main>
      
      {/* Mobile Drawer */}
      {mobileMenuOpen && (
        <div className="fixed inset-0 z-50 lg:hidden flex" onClick={() => setMobileMenuOpen(false)}>
          <div className="fixed inset-0 bg-black/40" />
          <div className="relative z-10 w-[260px] max-w-[85vw] h-full bg-[var(--portal-sidebar-bg)] border-r border-border flex flex-col">
            <button
              type="button"
              onClick={() => setMobileMenuOpen(false)}
              className="absolute right-2.5 top-2.5 w-7 h-7 rounded-md flex items-center justify-center text-text-muted hover:bg-surface"
              aria-label="Close menu"
            >
              <X className="w-4 h-4" />
            </button>
            <Sidebar mobile />
          </div>
        </div>
      )}
      
      <CreateProjectModal />
    </div>
  );
}
```

### 4.3 AdminShell (`src/components/shell/AdminShell.tsx`)

```tsx
'use client';

import { ReactNode, useState } from 'react';
import { Bot, Search, Send, X } from 'lucide-react';
import { AdminSidebar } from './AdminSidebar';
import { AdminTopbar } from './AdminTopbar';
import { useAdmin } from '@/context/AdminContext';

const ADMIN_QUICK_ROUTES = [
  { label: 'Overview', href: '/admin', group: 'Operate' },
  { label: 'Pricing & Products', href: '/admin/products', group: 'Operate' },
  { label: 'All Orders', href: '/admin/orders', group: 'Operate' },
  { label: 'Active Services', href: '/admin/services', group: 'Operate' },
  { label: 'SMM Orders & Providers', href: '/admin/smm/orders', group: 'Operate' },
  { label: 'Invoices & Formalization', href: '/admin/billing/invoices', group: 'Commerce' },
  { label: 'Cash & Vault Ledger', href: '/admin/billing/cash', group: 'Commerce' },
  { label: 'Transactions', href: '/admin/payments/transactions', group: 'Commerce' },
  { label: 'SEO Suite Providers', href: '/admin/seo/api', group: 'Growth' },
  { label: 'Reports & Analytics', href: '/admin/reports', group: 'Growth' },
  { label: 'Workspace Manager', href: '/admin/workspace-manager', group: 'Growth' },
  { label: 'Customers & Client 360', href: '/admin/clients', group: 'Clients' },
  { label: 'KYC Verification & GDPR', href: '/admin/customers/kyc', group: 'Clients' },
  { label: 'Support Tickets', href: '/admin/support/tickets', group: 'Clients' },
  { label: 'Integration Hub', href: '/admin/integrations', group: 'Platform' },
  { label: 'Platform Settings', href: '/admin/settings', group: 'Platform' },
  { label: 'Cron, Queues & Tasks', href: '/admin/automation', group: 'Maintenance' },
  { label: 'Backups & OTA Updates', href: '/admin/maintenance/backups', group: 'Maintenance' },
];

export function AdminShell({ children }: { children: ReactNode }) {
  const { mobileMenuOpen, setMobileMenuOpen, commandOpen, setCommandOpen, loonOpen, setLoonOpen } = useAdmin();
  const [query, setQuery] = useState('');
  const [loonInput, setLoonInput] = useState('');
  const [loonMessages, setLoonMessages] = useState<Array<{ role: 'assistant' | 'user'; text: string }>>([
    { role: 'assistant', text: 'Hi! I\'m Loon, your workspace-grounded admin copilot. Ask me about orders, overdue invoices, KYC queues, or SEO provider budgets.' },
  ]);
  
  const filteredRoutes = ADMIN_QUICK_ROUTES.filter(
    (r) => !query.trim() || r.label.toLowerCase().includes(query.toLowerCase()) || r.group.toLowerCase().includes(query.toLowerCase())
  );
  
  const sendLoon = (text: string) => {
    if (!text.trim()) return;
    setLoonMessages((prev) => [
      ...prev,
      { role: 'user', text: text.trim() },
      { role: 'assistant', text: `Grounded check: You currently have 4 active/pending orders, 2 overdue/unpaid invoices, 1 KYC document pending review, and all 14 SEO Suite workflows are healthy.` },
    ]);
    setLoonInput('');
  };
  
  return (
    <div className="app-shell--workspace">
      <AdminSidebar />
      <AdminTopbar />
      
      <main className="shell-content-surface">
        <div className="max-w-[1160px] mx-auto w-full">{children}</div>
      </main>
      
      {/* Mobile Drawer */}
      {mobileMenuOpen && (
        <div className="fixed inset-0 z-50 lg:hidden flex" onClick={() => setMobileMenuOpen(false)}>
          <div className="fixed inset-0 bg-black/40" />
          <div className="relative z-10 w-[260px] max-w-[85vw] h-full bg-[var(--admin-sidebar-bg)] border-r border-border flex flex-col">
            <button type="button" onClick={() => setMobileMenuOpen(false)} className="absolute right-2.5 top-2.5 w-7 h-7 rounded-md flex items-center justify-center text-text-muted hover:bg-surface" aria-label="Close menu">
              <X className="w-4 h-4" />
            </button>
            <AdminSidebar mobile />
          </div>
        </div>
      )}
      
      {/* Command Palette (⌘K) */}
      {commandOpen && (
        <div className="fixed inset-0 z-50 flex items-start justify-center pt-20 p-4 bg-black/45" onClick={() => setCommandOpen(false)}>
          <div className="cpki-card w-full max-w-lg overflow-hidden" style={{ boxShadow: 'var(--overlay-shadow)' }} onClick={(e) => e.stopPropagation()}>
            <div className="flex items-center gap-2 px-3.5 py-2.5 border-b border-border">
              <Search className="w-4 h-4 text-text-muted" />
              <input type="text" className="flex-1 bg-transparent text-sm outline-none" placeholder="Search pages, orders, customers..." value={query} onChange={(e) => setQuery(e.target.value)} autoFocus />
              <button type="button" onClick={() => setCommandOpen(false)} className="text-xs text-text-muted cursor-pointer">Esc</button>
            </div>
            <div className="max-h-80 overflow-y-auto p-1.5 space-y-0.5">
              {filteredRoutes.map((r) => (
                <a key={r.href} href={r.href} onClick={() => setCommandOpen(false)} className="flex items-center justify-between px-3 py-2 rounded-md text-sm hover:bg-surface">
                  <span className="font-medium">{r.label}</span>
                  <span className="text-[10px] text-text-muted">{r.group}</span>
                </a>
              ))}
            </div>
          </div>
        </div>
      )}
      
      {/* Loon AI Copilot Modal */}
      {loonOpen && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/45" onClick={() => setLoonOpen(false)}>
          <div className="cpki-card w-full max-w-lg overflow-hidden flex flex-col max-h-[80vh]" style={{ boxShadow: 'var(--overlay-shadow)' }} onClick={(e) => e.stopPropagation()}>
            <div className="px-4 py-3 border-b border-border flex items-center justify-between">
              <div className="flex items-center gap-2">
                <Bot className="w-4 h-4 text-primary" />
                <div>
                  <div className="text-sm font-semibold">Loon — Context-aware growth copilot</div>
                  <div className="text-[10px] text-success">Online · Grounded in your workspace data</div>
                </div>
              </div>
              <button type="button" onClick={() => setLoonOpen(false)} className="cursor-pointer"><X className="w-4 h-4" /></button>
            </div>
            <div className="p-4 flex-1 overflow-y-auto space-y-3">
              {loonMessages.map((m, i) => (
                <div key={i} className={cn('p-3 rounded-[10px] text-sm', m.role === 'assistant' ? 'bg-primary-light text-text-primary' : 'bg-accent-light ml-8 text-accent-text')}>
                  {m.text}
                </div>
              ))}
              <div className="flex flex-wrap gap-1.5 pt-1">
                {['Summarize overdue invoices', 'Check SEO provider health', 'Pending KYC reviews'].map((chip) => (
                  <button key={chip} type="button" onClick={() => sendLoon(chip)} className="cpki-btn cpki-btn-outline cpki-btn-xs rounded-full">{chip}</button>
                ))}
              </div>
            </div>
            <form onSubmit={(e) => { e.preventDefault(); sendLoon(loonInput); }} className="p-3 border-t border-border flex items-center gap-2">
              <input type="text" className="cpki-input flex-1" placeholder="Ask Loon anything about your workspace..." value={loonInput} onChange={(e) => setLoonInput(e.target.value)} />
              <button type="submit" className="cpki-btn cpki-btn-primary cpki-btn-sm"><Send className="w-3.5 h-3.5" /> Send</button>
            </form>
          </div>
        </div>
      )}
    </div>
  );
}
```

---

## 5. Utility Functions

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Format currency from cents
export function formatCurrency(cents: bigint | number, currency = 'USD', locale = 'en-US'): string {
  const amount = Number(cents) / 100;
  return new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount);
}

// Format date
export function formatDate(date: Date | string, options: Intl.DateTimeFormatOptions = { dateStyle: 'medium' }): string {
  return new Intl.DateTimeFormat('en-US', options).format(new Date(date));
}

// Truncate text
export function truncate(text: string, length: number): string {
  if (text.length <= length) return text;
  return text.slice(0, length).trim() + '…';
}

// Generate ID
export function generateId(prefix = ''): string {
  return `${prefix}${Math.random().toString(36).slice(2, 10)}`;
}
```

---

## 6. Theme Provider

```tsx
// src/components/ThemeProvider.tsx
'use client';

import { createContext, useContext, useEffect, useState, ReactNode } from 'react';

type Theme = 'light' | 'dark' | 'system';

interface ThemeContextType {
  theme: Theme;
  resolvedTheme: 'light' | 'dark';
  setTheme: (theme: Theme) => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export function ThemeProvider({ children, defaultTheme = 'system' }: { children: ReactNode; defaultTheme?: Theme }) {
  const [theme, setTheme] = useState<Theme>(defaultTheme);
  const [resolvedTheme, setResolvedTheme] = useState<'light' | 'dark'>('light');
  const [mounted, setMounted] = useState(false);
  
  useEffect(() => {
    setMounted(true);
    const stored = localStorage.getItem('theme') as Theme | null;
    if (stored) setTheme(stored);
  }, []);
  
  useEffect(() => {
    if (!mounted) return;
    const root = document.documentElement;
    let resolved: 'light' | 'dark';
    
    if (theme === 'system') {
      resolved = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    } else {
      resolved = theme;
    }
    
    root.setAttribute('data-theme', resolved);
    setResolvedTheme(resolved);
    localStorage.setItem('theme', theme);
  }, [theme, mounted]);
  
  useEffect(() => {
    if (!mounted || theme !== 'system') return;
    const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
    const handleChange = (e: MediaQueryListEvent) => {
      const resolved = e.matches ? 'dark' : 'light';
      document.documentElement.setAttribute('data-theme', resolved);
      setResolvedTheme(resolved);
    };
    mediaQuery.addEventListener('change', handleChange);
    return () => mediaQuery.removeEventListener('change', handleChange);
  }, [theme, mounted]);
  
  if (!mounted) return <>{children}</>;
  
  return (
    <ThemeContext.Provider value={{ theme, resolvedTheme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}
```

---

## 7. Icon System

```typescript
// src/components/ui/Icons.ts
// Re-export all Lucide icons used in the design system
export {
  // Navigation
  Menu, X, ChevronLeft, ChevronRight, ChevronDown, ChevronUp,
  // Actions
  Search, Settings, User, LogOut, Bell, Moon, Sun, Globe,
  // Status
  Check, CheckCircle, AlertCircle, Info, XCircle, Loader2,
  // Content
  FileText, Image, Video, Music, Code, Database, Server,
  // Commerce
  CreditCard, DollarSign, ShoppingCart, Package, Tag, Receipt,
  // Marketing
  BarChart3, TrendingUp, Target, Zap, Shield, Layers,
  // Communication
  Mail, MessageSquare, Send, Phone, Bot,
  // SEO
  Search, Globe, Link, ExternalLink, Eye, EyeOff,
} from 'lucide-react';
```

---

## 8. Form Components (React Hook Form + Zod)

```tsx
// src/components/ui/FormField.tsx
import { useFormContext, Controller } from 'react-hook-form';
import { Input } from './Input';
import { cn } from '@/lib/utils';

interface FormFieldProps {
  name: string;
  label?: string;
  error?: string;
  hint?: string;
  iconLeft?: React.ReactNode;
  iconRight?: React.ReactNode;
  className?: string;
  as?: 'input' | 'textarea' | 'select';
  options?: { value: string; label: string }[];
}

export function FormField({ name, label, error, hint, iconLeft, iconRight, className, as = 'input', options, ...props }: FormFieldProps) {
  const { control, formState: { errors } } = useFormContext();
  const fieldError = error || errors[name]?.message;
  
  if (as === 'textarea') {
    return (
      <Controller
        name={name}
        control={control}
        render={({ field }) => (
          <div className={cn('w-full', className)}>
            {label && <label className="block text-sm font-medium text-text-primary mb-1.5">{label}</label>}
            <textarea
              {...field}
              className={cn(
                'w-full rounded-lg border bg-white text-text-primary placeholder-text-muted resize-y min-h-[100px]',
                'focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent',
                fieldError && 'border-error focus:ring-error',
                !fieldError && 'border-border hover:border-border-strong'
              )}
              aria-invalid={fieldError ? 'true' : 'false'}
            />
            {fieldError && <p className="mt-1.5 text-xs text-error" role="alert">{fieldError}</p>}
            {hint && !fieldError && <p className="mt-1.5 text-xs text-text-muted">{hint}</p>}
          </div>
        )}
      />
    );
  }
  
  if (as === 'select') {
    return (
      <Controller
        name={name}
        control={control}
        render={({ field }) => (
          <div className={cn('w-full', className)}>
            {label && <label className="block text-sm font-medium text-text-primary mb-1.5">{label}</label>}
            <select
              {...field}
              className={cn(
                'w-full rounded-lg border bg-white text-text-primary py-2.5 px-3',
                'focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent',
                fieldError && 'border-error focus:ring-error',
                !fieldError && 'border-border hover:border-border-strong'
              )}
              aria-invalid={fieldError ? 'true' : 'false'}
            >
              {options?.map((opt) => (
                <option key={opt.value} value={opt.value}>{opt.label}</option>
              ))}
            </select>
            {fieldError && <p className="mt-1.5 text-xs text-error" role="alert">{fieldError}</p>}
          </div>
        )}
      />
    );
  }
  
  return (
    <Controller
      name={name}
      control={control}
      render={({ field }) => (
        <Input
          {...field}
          {...props}
          label={label}
          error={fieldError}
          hint={hint}
          iconLeft={iconLeft}
          iconRight={iconRight}
          className={className}
        />
      )}
    />
  );
}
```

---

## 9. Component Export Barrel

```typescript
// src/components/ui/index.ts
export { Button } from './Button';
export { Input } from './Input';
export { Card } from './Card';
export { Badge } from './Badge';
export { DataTable } from './DataTable';
export { Modal } from './Modal';
export { Portal } from './Portal';
export { Dropdown } from './Dropdown';
export { Tabs } from './Tabs';
export { FormField } from './FormField';
export { PageHeader } from './PageHeader';
export { CreateProjectModal } from './CreateProjectModal';
export * from './Icons';
```

```typescript
// src/components/shell/index.ts
export { MarketingShell } from './MarketingShell';
export { PortalShell } from './PortalShell';
export { AdminShell } from './AdminShell';
export { Sidebar } from './Sidebar';
export { Topbar } from './Topbar';
export { AdminSidebar } from './AdminSidebar';
export { AdminTopbar } from './AdminTopbar';
```

```typescript
// src/components/marketing/index.ts
export { Navbar } from './Navbar';
export { Footer } from './Footer';
export { ServiceDetailView } from './ServiceDetailView';
export { ServiceIcon } from './ServiceIcon';
```

---

## 10. Implementation Checklist

### Phase 1: Design Tokens & Config
- [ ] Create `src/app/globals.css` with all CSS custom properties
- [ ] Create `tailwind.config.ts` extending design tokens
- [ ] Configure `postcss.config.mjs`
- [ ] Set up Google Fonts preconnect in layout

### Phase 2: Base Components
- [ ] Button (all variants, sizes, loading state)
- [ ] Input (label, error, hint, icons)
- [ ] Card (variants, padding, hover)
- [ ] Badge (variants, sizes, dot indicator)
- [ ] DataTable (sorting, striping, hover, empty state)
- [ ] Modal (portal, focus trap, sizes, animations)
- [ ] Dropdown (portal, keyboard nav, dividers)
- [ ] Tabs (3 variants, keyboard nav)
- [ ] FormField (RHF + Zod integration)
- [ ] PageHeader (title, subtitle, action)
- [ ] CreateProjectModal

### Phase 3: Layout Shells
- [ ] MarketingShell (Navbar + Footer)
- [ ] PortalShell (Sidebar + Topbar + Mobile drawer)
- [ ] AdminShell (Sidebar + Topbar + Command Palette + Loon)
- [ ] Sidebar components (collapsible, mobile, groups)
- [ ] Topbar components (breadcrumbs, search, user menu)

### Phase 4: Marketing Components
- [ ] Navbar (audience selector, nav, CTA)
- [ ] Footer (4-column, newsletter, legal)
- [ ] ServiceDetailView (category, price, deliverables, metrics)
- [ ] ServiceIcon (SVG icons for 13 services)

### Phase 5: Theme & Utilities
- [ ] ThemeProvider (light/dark/system, localStorage)
- [ ] cn utility (clsx + tailwind-merge)
- [ ] Formatters (currency, date, truncate)
- [ ] Icon barrel export

---

*Design system specification completed: 2026-12-01*
*All tokens, components, and patterns documented for implementation*
*Ready for Phase 2 foundation work*