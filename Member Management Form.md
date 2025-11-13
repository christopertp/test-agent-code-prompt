import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

// Asumsi: Instance Prisma sudah dikonfigurasi dan di-export sebagai singleton
// import { PrismaClient } from "@prisma/client";
// export const prisma = new PrismaClient(); // Disediakan oleh lingkungan Next.js yang sesungguhnya

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Tipe respons standar untuk Server Actions
export type ActionResponse = {
    success?: string;
    error?: string;
};

// Fungsi untuk memformat tanggal (Format DD/MM/YYYY)
export function formatDate(date: Date | string): string {
  if (!(date instanceof Date)) {
    date = new Date(date);
  }

  const day = String(date.getDate()).padStart(2, '0');
  const month = String(date.getMonth() + 1).padStart(2, '0'); // Bulan dimulai dari 0
  const year = date.getFullYear();

  return `${day}/${month}/${year}`;
}

// Fungsi untuk menyingkat string (untuk tampilan di tabel)
export function truncateString(str: string | null | undefined, maxLength: number = 20): string {
    if (!str) return 'N/A';
    return str.length > maxLength ? str.substring(0, maxLength) + '...' : str;
};
