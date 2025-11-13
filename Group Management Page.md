'use client'; // Menambahkan 'use client' karena ada penggunaan useState di dalam file ini

import React, { useState } from 'react'; // Diperlukan untuk GroupEditButton

// --- SIMULASI IMPOR DAN ALIAS UNTUK MENGHINDARI RESOLUSI PATH ERROR ---

// SIMULASI: Layout Component
const Layout = ({ children }: { children: React.ReactNode }) => (
    <div className="min-h-screen bg-gray-50 lg:pl-64 p-8">
        <header className="mb-8 p-4 bg-white shadow rounded-lg">
            <h1 className="text-xl font-bold text-indigo-700">AMAK - Mock Layout</h1>
        </header>
        {children}
    </div>
);

// SIMULASI: Utility Functions
const truncateString = (str: string | null | undefined, maxLength: number = 20): string => {
    if (!str) return 'N/A';
    return str.length > maxLength ? str.substring(0, maxLength) + '...' : str;
};

// SIMULASI: GroupForm Component
const GroupForm = ({ action, leaderOptions }: { action: (formData: FormData) => Promise<any>, leaderOptions: any[] }) => (
    <div className="p-4 bg-blue-50 border border-blue-200 rounded-lg text-blue-700">
        <p className="font-semibold">Placeholder: GroupForm</p>
        <p className="text-sm">Formulir CRUD Group akan ditampilkan di sini (Mode Edit/Tambah).</p>
    </div>
);

// SIMULASI: Server Actions
// Karena tidak bisa impor, kita definisikan fungsi mock agar kode kompilasi
const fetchGroups = async () => {
  // Mock data untuk simulasi
  const mockGroups = [
    { id: 'group-1', name: 'Komsel Pemuda A', leaderId: 'leader-1', leader: { fullName: 'Jane Smith PK' } },
    { id: 'group-2', name: 'Komsel Dewasa B', leaderId: null, leader: null },
  ];
  const mockLeaders = [{ id: 'leader-1', fullName: 'Jane Smith PK' }];
  return { groups: mockGroups, leaderOptions: mockLeaders };
};

const manageGroupAction = async (formData: FormData) => ({ success: 'Simulasi aksi berhasil.' });
const deleteGroupAction = async (formData: FormData) => ({ success: 'Simulasi hapus berhasil.' });

// -----------------------------------------------------------------------------

// --- MOCK RBAC SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; 
// -----------------------

// Asumsi Model Type
type CellGroup = { id: string, name: string, leaderId: string | null, leader?: { fullName: string } };

// Komponen Pembantu untuk Tombol Edit (Harus Client Component)
const GroupEditButton = ({ group, leaderOptions, action }: { 
    group: CellGroup, 
    leaderOptions: any[], 
    action: (formData: FormData) => Promise<any> 
}) => {
    // State tidak digunakan karena kita hanya membuat simulasi tombol.
    return (
        <button
            // Menggunakan window.alert sebagai simulasi modal/dialog
            onClick={() => {
                alert(`Simulasi Edit: ${group.name}\n\nDi aplikasi nyata, ini akan membuka modal GroupForm.`);
            }}
            className="text-indigo-600 hover:text-indigo-900 text-sm font-medium transition-colors"
        >
            Edit
        </button>
    );
};


export default async function GroupsPage() {
  // Panggil mock fetchGroups
  const { groups, leaderOptions } = await fetchGroups();

  const isAdmin = MOCK_USER_ROLE === 'Admin';
  const showForm = isAdmin;

  // Gabungkan manageGroupAction dan deleteGroupAction (Simulasi)
  const combinedAction = async (formData: FormData) => {
    const id = formData.get('id') as string | null;
    const name = formData.get('name') as string | null;
    
    // Logika simulasi gabungan action
    if (name) {
        // Asumsi ini adalah aksi CREATE/UPDATE
        return manageGroupAction(formData);
    } else if (id && !name) {
        // Asumsi ini adalah aksi DELETE (jika form dikirim tanpa nama group, hanya ID)
        return deleteGroupAction(formData);
    }
    return { error: 'Aksi tidak valid.' };
  };

  return (
    <Layout>
      <div className="max-w-7xl mx-auto space-y-8">
        <h1 className="text-3xl font-bold text-gray-900">
          {isAdmin ? 'Manajemen Kelompok Sel' : 'Kelompok Sel Saya'}
        </h1>

        {/* Form Tambah/Edit Group (Hanya untuk Admin) */}
        {showForm && (
          <div className="bg-white p-6 rounded-xl shadow-md">
            <GroupForm action={combinedAction} leaderOptions={leaderOptions} />
          </div>
        )}

        {/* Daftar Kelompok Sel */}
        <div className="bg-white p-6 rounded-xl shadow-md">
          <h2 className="text-xl font-semibold mb-4 text-gray-700">Daftar Komsel ({groups.length})</h2>
          
          <div className="overflow-x-auto">
            <table className="min-w-full divide-y divide-gray-200">
              <thead className="bg-gray-50">
                <tr>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Komsel</th>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Pemimpin (PK)</th>
                  {isAdmin && <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>}
                </tr>
              </thead>
              <tbody className="bg-white divide-y divide-gray-200">
                {groups.map((group) => (
                  <tr key={group.id} className="hover:bg-gray-50">
                    <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                      {group.name}
                    </td>
                    <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                      {group.leader ? group.leader.fullName : 'Belum Ditentukan'}
                    </td>
                    {isAdmin && (
                      <td className="px-6 py-4 whitespace-nowrap text-sm font-medium">
                        <GroupEditButton group={group} leaderOptions={leaderOptions} action={combinedAction} />
                      </td>
                    )}
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
          
          {groups.length === 0 && (
            <p className="text-center py-10 text-gray-500">
              {isAdmin ? 'Belum ada Kelompok Sel yang terdaftar.' : 'Anda belum terdaftar sebagai pemimpin Komsel.'}
            </p>
          )}
        </div>
      </div>
    </Layout>
  );
}
