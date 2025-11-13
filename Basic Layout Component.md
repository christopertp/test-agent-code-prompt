'use client';

// Mengganti import Next.js yang bermasalah dengan implementasi native/simulasi
// import Link from 'next/link';
// import { usePathname } from 'next/navigation';
import { cn } from '@/lib/utils';
import React, { useState } from 'react';

// --- SIMULASI HOOK NEXT.JS UNTUK LINGKUNGAN INI ---
const usePathname = () => {
    // Di lingkungan nyata, ini akan menjadi usePathname() dari next/navigation
    if (typeof window !== 'undefined') {
        return window.location.pathname;
    }
    return '/'; // Default path di server/build
};

const Link = ({ href, children, className, onClick }: { href: string, children: React.ReactNode, className?: string, onClick?: () => void }) => {
    // Di lingkungan nyata, ini akan menjadi komponen Link dari next/link
    return (
        <a href={href} className={className} onClick={onClick}>
            {children}
        </a>
    );
};
// ----------------------------------------------------

// --- MOCK RBAC SETUP (Diposisikan di sini untuk demo Client Component) ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; // Ganti ke 'PK' untuk tes akses Pemimpin Komsel
const MOCK_USER_NAME = MOCK_USER_ROLE === 'Admin' ? 'Admin Pusat' : 'Pemimpin Komsel A';
// ------------------------------------------------------------------------

const navItems: { href: string; label: string; roles: Role[] }[] = [
  { href: '/', label: 'Dashboard', roles: ['Admin', 'PK'] },
  { href: '/attendance', label: 'Absensi Cepat', roles: ['PK'] },
  { href: '/groups', label: 'Kelompok Sel', roles: ['Admin', 'PK'] },
  { href: '/members', label: 'Anggota', roles: ['Admin', 'PK'] },
  { href: '/reports', label: 'Laporan', roles: ['Admin', 'PK'] },
];

const Sidebar = ({ isOpen, onClose }: { isOpen: boolean, onClose: () => void }) => {
  const pathname = usePathname();

  const filteredNavItems = navItems.filter(item => item.roles.includes(MOCK_USER_ROLE));

  return (
    <div
      className={cn(
        'fixed inset-y-0 left-0 z-50 w-64 bg-white border-r transform transition-transform duration-300 ease-in-out lg:translate-x-0',
        isOpen ? 'translate-x-0' : '-translate-x-full'
      )}
    >
      <div className="p-4 flex flex-col h-full">
        <div className="flex items-center justify-between mb-8">
          <h1 className="text-xl font-bold text-indigo-700">AMAK - {MOCK_USER_ROLE}</h1>
          <button onClick={onClose} className="lg:hidden text-gray-500 hover:text-indigo-600">
            <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
        <nav className="space-y-2 flex-grow">
          {filteredNavItems.map((item) => (
            <Link
              key={item.href}
              href={item.href}
              className={cn(
                'flex items-center p-3 text-sm font-medium rounded-lg transition-colors',
                pathname === item.href || (pathname === '/' && item.href === '/')
                  ? 'bg-indigo-500 text-white shadow-lg'
                  : 'text-gray-600 hover:bg-indigo-50 hover:text-indigo-600'
              )}
              onClick={onClose} // Close sidebar on mobile after click
            >
              {item.label}
            </Link>
          ))}
        </nav>
        <div className="pt-4 border-t">
            <p className="text-xs text-gray-500">Masuk sebagai:</p>
            <p className="font-semibold text-gray-800">{MOCK_USER_NAME}</p>
        </div>
      </div>
    </div>
  );
};

export default function Layout({ children }: { children: React.ReactNode }) {
  const [isSidebarOpen, setIsSidebarOpen] = useState(false);

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Overlay for mobile */}
      <div
        className={cn(
          'fixed inset-0 bg-black opacity-50 z-40 transition-opacity duration-300 lg:hidden',
          isSidebarOpen ? 'block' : 'hidden'
        )}
        onClick={() => setIsSidebarOpen(false)}
      ></div>

      {/* Sidebar */}
      <Sidebar isOpen={isSidebarOpen} onClose={() => setIsSidebarOpen(false)} />

      {/* Main Content Area */}
      <div className="lg:pl-64 flex flex-col">
        {/* Header/Navbar */}
        <header className="sticky top-0 z-30 bg-white shadow-sm border-b p-4 lg:hidden">
          <div className="flex items-center justify-between">
            <button
              onClick={() => setIsSidebarOpen(true)}
              className="p-2 text-gray-500 rounded-lg hover:bg-gray-100 focus:outline-none"
            >
              <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16M4 18h7" />
              </svg>
            </button>
            <h1 className="text-lg font-bold text-indigo-700">AMAK</h1>
            <div className="w-6"></div> {/* Placeholder for balance */}
          </div>
        </header>

        {/* Page Content */}
        <main className="flex-grow p-4 sm:p-6 md:p-8">
          {children}
        </main>
      </div>
    </div>
  );
}
