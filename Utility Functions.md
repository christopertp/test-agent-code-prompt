import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

// Fungsi untuk menggabungkan class Tailwind
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// Fungsi untuk format tanggal menjadi DD/MM/YYYY
export function formatDate(date: Date | string): string {
  if (!date) return 'N/A';
  const d = new Date(date);
  const day = String(d.getDate()).padStart(2, '0');
  const month = String(d.getMonth() + 1).padStart(2, '0');
  const year = d.getFullYear();
  return `${day}/${month}/${year}`;
}

// Fungsi untuk membatasi string dan menambahkan elipsis
export function truncateString(str: string | null | undefined, maxLength: number = 20): string {
  if (!str) return '';
  return str.length > maxLength ? str.substring(0, maxLength) + '...' : str;
}

// Skema Respon Server Action
export type ActionResponse = {
  success?: string;
  error?: string;
};
